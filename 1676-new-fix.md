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
