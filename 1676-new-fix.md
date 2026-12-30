## 1

I'm on it. I've compared these four screenshots, and here's what I see so far. Send the rest whenever you're ready.

**1. The order inside each alpha looks almost reversed between legacy and modern.**

| Alpha | Legacy | Modern |
|---|---|---|
| 99a | Inland, North Texas, Stacy Scott | Stacy Scott, Inland |
| 99d (CSED rows) | Troy Suggs, TD Nail Bar, Adams & Henderson, Industrial Transmission | Industrial Transmission, Adams & Henderson, … Troy Suggs |
| 99c | Jose Chavez, Ronald Jeans, Simone Jeanes, Jennifer Kennett, Carlos Sandoval, Lawrence, Ludyn, Law Offices | Law Offices, Lawrence, Jose Chavez, Simone Jeanes, Jennifer Kennett, Ludyn, Ronald Jeans, Carlos Sandoval |

In 99a and 99d it's an exact reversal. In 99c it's partly reversed. There are two possible explanations:
- Legacy sorts MODELRANK in the opposite direction from what we assumed. The code we found says descending, but this list may come from a different path.
- The two databases hold different MODELRANK values. MODELRANK is recalculated every night, and legacy Dev and modern Dev are loaded separately.

The only way to tell them apart is to compare the actual MODELRANK values.

**2. Some cases are missing, and North Texas has a different priority.** Legacy shows several cases that modern doesn't show under the same alpha: North Texas (99a), Arjumand Hash (99b), Trisha Dipprey (99c), Pablo Filomeno and TD Nail Bar (99d). North Texas has priority 99 in legacy but 105 in modern. That means the priority number itself (RISK) is different, not just the letter. My guess is the others moved to a different alpha in modern for the same reason. RISK, ARISK and MODELRANK all come from the nightly ETL, so this is a data difference between the two databases, not a sorting bug.

**Please run this in both the legacy and modern databases, today, for the same RO:**
```sql
SELECT b.RISK, b.ARISK, b.MODELRANK, SUBSTR(a.NATP,1,30) AS name, a.COREFS
FROM COREDIAL a
JOIN TINSUMMARY b ON a.CORESID = b.TINSID
WHERE a.PROID = 25054517
  AND b.RISK IN (99, 101, 105)
ORDER BY b.RISK, b.ARISK, b.MODELRANK DESC;
```
No TINs are selected, so the screenshots are safe to send. They'll show:
- whether North Texas really is 99 in one database and 105 in the other
- where the missing cases ended up in modern
- whether MODELRANK, compared side by side, explains the reversed order

If modern's MODELRANK DESC order matches the modern screen, our sort is correct. Any remaining difference would then be in the data or in the direction legacy sorts. If MODELRANK is the same in both databases but the order is still reversed, we flip the sort, which is a small change.

Also, where does the legacy spreadsheet come from? Is it an export from the legacy High Priority screen, or a separate report? A report can sort differently from the screen.


### 2

That's a useful result. If both Dev databases return exactly the same RISK, ARISK and MODELRANK, then the data in Dev is identical. That suggests the legacy spreadsheet came from **Prod**, where the nightly values are different. Here's a blurb for Teams:

---
Hi Sam and Diane, for EN-1676 (High Priority sort order), could you run this read-only query in **Prod**, against both legacy ALS and ENTITY, and send me the results?

```sql
SELECT b.RISK, b.ARISK, b.MODELRANK, SUBSTR(a.NATP,1,30) AS name, a.COREFS
FROM COREDIAL a
JOIN TINSUMMARY b ON a.CORESID = b.TINSID
WHERE a.PROID = 25054517
  AND b.RISK IN (99, 101, 105)
ORDER BY b.RISK, b.ARISK, b.MODELRANK DESC;
```

In Dev, legacy and ENTITY return identical results, so I'd like to see whether Prod is different. A few things would help:
- Please run both on the same day. MODELRANK is recalculated every night, so results from different days won't line up.
- Note the date and time of each run.
- If possible, also export the legacy High Priority screen for RO 25054517 at about the same time.
- Was the legacy spreadsheet I'm comparing against exported from Prod? If so, roughly when?

The query doesn't select TINs. Thanks!

---

While we wait, please run this in **modern Dev** for the same RO and compare it with the modern Dev High Priority screen:
```sql
SELECT b.RISK, b.ARISK, b.MODELRANK, SUBSTR(a.NATP,1,30) AS name
FROM COREDIAL a JOIN TINSUMMARY b ON a.CORESID = b.TINSID
WHERE a.PROID = 25054517 AND b.RISK = 99
ORDER BY b.ARISK, b.MODELRANK DESC;
```
If the rows come out in the same order as the screen, our sort is correct. That would mean the legacy spreadsheet differs only because it was taken from different data. If the order doesn't match, the problem is in our code, and I'll trace it.

### 3

This is good news, and it doesn't point to different code in Prod. Here's what the three files show.

**1. Legacy Prod sorts exactly the way we do.** In your first image, every alpha is in ARISK order with MODELRANK descending. For example, 99c goes 26,514, then 23,321, 21,268, 20,917 and down from there. That's the same rule modern uses.

**2. Everything except four rows matches.** Legacy Prod has 4 rows the other two files don't:
- North Texas (99a, 112,803)
- Arjumand Hashmi (99b)
- Trisha Dipprey (99c)
- TD Nail Bar (99d)

Remove those 4 and the three files are identical row for row, with the same MODELRANK values. So the rows after North Texas aren't really ordered differently. Everything just shifts down because extra cases were inserted. **The difference is which cases exist at RISK 99 for this RO, not the sort.** In modern, North Texas is RISK 105, so it moves out of 99a.

**Two quick checks will pin it down:**
1. Are `entity-output` and `als-legacy-output` from Dev or Prod? Just yes or no for each.
2. Please run this in legacy Prod and in modern, wherever the other file came from:
```sql
SELECT b.RISK, b.ARISK, b.MODELRANK, a.PROID, SUBSTR(a.NATP,1,30) AS name
FROM COREDIAL a JOIN TINSUMMARY b ON a.CORESID = b.TINSID
WHERE a.NATP LIKE 'NORTH TEXAS SERVICE%' OR a.NATP LIKE 'ARJUMAND%'
   OR a.NATP LIKE 'TRISHA L DIPPREY%' OR a.NATP LIKE 'TD NAIL BAR%';
```
The result tells us which kind of problem this is:
- Same PROID but a different RISK: the nightly risk calculation differs between the environments. That's an ETL or data question, like EN-1884, not an EN-1676 issue.
- Missing or a different PROID: the case wasn't loaded, or was assigned elsewhere. That's also data.

**3. One open question about the original legacy screen export** (the High Priority sheet). Its order inside each alpha doesn't match legacy's own MODELRANK order. In 99c, for example, Trisha comes first and Law Offices comes last. So the export either sorts by something else or was re-sorted in Excel. In that sheet, is the TIN column ascending within each alpha? Just yes or no, no TINs please.

You're close. The sort code itself looks correct on both sides.

### 4

Here are notes and queries for the call with Samuel.

**Goal:** find out why 4 cases have RISK 99 in legacy Prod but 103/105 in legacy Dev and modern Dev, when all three load the same files on the same day.

**Facts to open with (they're in your spreadsheets):**
- Legacy Dev and modern Dev have the same RISK, ARISK and MODELRANK for RO 25054517.
- Legacy Prod matches them except for 4 cases, which have the same MODELRANK and ARISK but RISK 99 instead of 103/105.
- So the legacy code and the modern code agree. Legacy Prod is the outlier.

**Questions for Samuel:**
1. Which program or procedure sets `TINSUMMARY.RISK`, and is it the same build in legacy Prod and legacy Dev?
2. Does anything in Prod change RISK after the load, such as a manual override, a separate job, or a trigger?
3. Do the RISK rules read any threshold or code tables? Do those tables match between Prod and Dev?
4. Does RISK get assigned by ranking or bucketing (NTILE, ROWNUM, "top N")? If it does, a missing tie-breaker could explain it, the same as EN-1884.

**Queries.** Run each in legacy Prod (Samuel) and in legacy Dev (you), then compare. None of them return TINs.

1. Confirm the environment:
```sql
SELECT SYS_CONTEXT('USERENV','DB_NAME') db, SYS_CONTEXT('USERENV','SERVICE_NAME') svc, SYSDATE FROM dual;
```
2. Find the code that writes RISK:
```sql
SELECT owner, name, type, line, TRIM(text) text
FROM all_source
WHERE (UPPER(text) LIKE '%RISK%=%' OR UPPER(text) LIKE '%RISK%:=%')
  AND name IN (SELECT name FROM all_dependencies WHERE referenced_name = 'TINSUMMARY')
ORDER BY owner, name, line;
```
3. Check whether the code versions differ, using the object names from query 2:
```sql
SELECT owner, object_name, object_type, last_ddl_time, status
FROM all_objects
WHERE object_name IN ('<names from query 2>')
ORDER BY object_name;
```
4. Look for triggers that could change RISK after the load:
```sql
SELECT owner, trigger_name, triggering_event, status
FROM all_triggers WHERE table_name = 'TINSUMMARY';
```
5. Compare the 4 cases' other columns:
```sql
SELECT b.*
FROM COREDIAL a JOIN TINSUMMARY b ON a.CORESID = b.TINSID
WHERE a.PROID = 25054517
  AND (a.NATP LIKE 'NORTH TEXAS SERVICE%' OR a.NATP LIKE 'ARJUMAND F%'
    OR a.NATP LIKE 'TRISHA L DIPPREY%' OR a.NATP LIKE 'TD NAIL BAR%');
```
In query 5, remove TIN columns from the output before you share it. Then look for any column besides RISK that differs between Prod and Dev. That column is probably what feeds RISK.

**What each result would mean:**
- **The code differs (last_ddl_time or source):** legacy Prod runs a different build. Modern should match whichever version the business says is correct.
- **A trigger or override exists in Prod:** RISK is being changed after the load. We'd need to know whether modern should copy that step.
- **An input column or reference table differs:** it's a data or config difference, not a code bug.
- **Ranking without a tie-breaker:** same fix as EN-1884.

**Close the call with:** who owns each follow-up, and whether the tester should compare legacy Dev against modern Dev for sign-off on EN-1676.

Send me the results afterward and I'll help you read them.
