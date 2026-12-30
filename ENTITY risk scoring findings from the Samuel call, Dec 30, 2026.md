# ENTITY risk scoring: findings from the Samuel call, Dec 30, 2026

Dec 30, 2026 · @Santosh Srinivasaiah

**EN-1676 (priority order):** the four priority differences are most likely caused by accrual data that legacy Prod has and Dev and Test do not. Model rank and alpha match for all four cases. The accrual amounts for these cases have not been checked yet.

**EN-1884 (alpha risk):** Samuel found errors in the current model rank function and has rebuilt it. Samuel will propose the change to the business team, and the ticket is on hold until they respond.

Parts 1 and 2 are written for the client. Parts 3 to 5 are internal and should be removed before this file is shared. Taxpayer names are left out throughout.

# Part 1. Client notes: EN-1676, priority differences

## Summary

Modern ENTITY sorts High Priority cases by the rule in the legacy code. For the revenue officer (RO) we tested, the remaining differences come from four cases. Legacy Prod gives them priority 99, while modern Dev gives them 103 or 105.

The most likely reason is accrual: the extra taxes and fees added to a case when there is a lien. Accrual can hold a case at priority 99, and that data is not carried over to Dev or Test. We are asking for one check in legacy Prod to confirm this.

## What we compared

| Case | Legacy Prod | Modern Dev | Model rank | Alpha |
| --- | --- | --- | --- | --- |
| Case 1 | 99a | 105a | Same | Same |
| Case 2 | 99b | 103b | Same | Same |
| Case 3 | 99c | 103 or 105, alpha c | Same | Same |
| Case 4 | 99d | 103 or 105, alpha d | Same | Same |

Only the priority number differs. In legacy Prod these cases appear in the 99 group. In modern Dev they appear lower, in the 103 or 105 group, so the rows around them shift too.

## How accrual affects priority

1. When a case has a lien, extra taxes and fees are added to its balance.
2. The weekly priority calculation looks at cases that were already priority 99 and adds up their accrual from the previous week’s data.
3. A case keeps priority 99 when its accrual total is above $1.5 million and its total assessed amount is above $300,000.
4. Without accrual data, a case cannot meet this rule. It gets the priority that the other rules give it, such as 103 or 105.

Priority 99 is the highest priority, so losing it moves a case down the list.

## Why model rank and alpha still match

Model rank uses the total assessed amount and does not use accrual. Missing accrual data can therefore change the priority number while model rank stays the same. That is the pattern in all four cases.

## Why we believe modern is working correctly

- **The sort rule is the same.** The legacy code and modern both sort by priority and alpha, then by model rank from highest to lowest. Modern adds TIN as a last step so that ties always come out in the same order. We have not yet compared the legacy and modern Dev screens side by side on the same day.
- **The scores match.** Model rank and alpha are the same in legacy Prod and modern Dev, including for the four cases.
- **The difference is limited.** For the tested RO, the four priority values are the only differences we found between the legacy Prod query results and modern Dev.
- **Legacy Dev shows the same priorities as modern Dev.** Neither environment has the accrual data. We treat this as supporting evidence only, because we still need to confirm that the legacy Dev priority calculation has run recently.
- **The accrual rule exists in modern.** It is part of the weekly priority calculation. It has not been tested with real accrual data, because Dev and Test do not have any.

## Why Dev and Test will not always match Prod

- **Accrual data stays in Prod.** Dev and Test do not receive it.
- **Timing matters.** Accrual is updated on Tuesdays at 10:00 AM Eastern. A comparison made on Monday, or after a late or failed update, can show different priorities.
- **There is no pre-production environment with accrual data.** Final acceptance testing of accrual-driven priorities needs one.

## How to read these differences during UAT

| What you see | What it likely means | What to do |
| --- | --- | --- |
| Legacy Prod is 99, Dev or Test is higher (103, 105, 107 and so on), and model rank and alpha match | Probably accrual | Record it as a probable accrual difference and confirm the accrual amount in legacy Prod |
| Priority differs and neither value is 99 | Not explained by this finding | Report it |
| Model rank or alpha differs | Not explained by accrual | Report it. For TDI cases, see EN-1884 |
| Same priority, alpha and model rank, but a different order | Not explained by accrual | Report it with same-day screenshots from both systems |

## What we need from you

1. Please confirm that differences matching the first row above can be recorded as probable accrual differences and not as defects.
2. Please help us arrange a check of the accrual and total assessed amounts for the four cases in legacy Prod.
3. Please compare legacy and modern in the same environment on the same day when checking the sort order.
4. Please tell us whether a test environment with accrual data is possible, so that this rule can be fully tested.

## Email to the client: EN-1676

**Subject:** EN-1676: Priority differences between legacy Prod and modern Dev

Hi Sarah and Eric,

We reviewed the High Priority differences you reported for EN-1676. They come from four cases, and the most likely cause is accrual data that is available in legacy Prod but not in Dev or Test.

All four cases are priority 99 in legacy Prod and 103 or 105 in modern Dev. Their model rank and alpha are the same in both. Modern also uses the sort rule from the legacy code: priority and alpha first, then model rank from highest to lowest. We still plan to compare the legacy and modern Dev screens on the same day to confirm the order.

When a case has a lien, extra taxes and fees are added to the balance. A case that was already priority 99 stays there if its accrual is above $1.5 million and its total assessed amount is above $300,000. Dev and Test do not receive accrual data, so these cases fall to their next priority. Model rank does not use accrual, which is why it still matches.

We have not yet checked the accrual amounts for these four cases, so we would like to confirm this before closing the item. Could you help with the following?

1. Help us arrange a check of the accrual and total assessed amounts for the four cases in legacy Prod.
2. Confirm that, during UAT, a case can be recorded as a probable accrual difference when it is 99 in legacy Prod, higher in Dev or Test, and has the same model rank and alpha.
3. Compare legacy and modern in the same environment on the same day when checking the sort order.
4. Let us know whether a test environment with accrual data is possible.

Accrual is updated on Tuesdays at 10:00 AM Eastern, so the day of a comparison can also affect the results.

Please let us know if you see this differently or have other examples we should review.

Thank you,\
Santosh

# Part 2. Client notes: EN-1884, alpha risk

## Summary

Some alpha scores differ between legacy and modern because the current scoring code has two weaknesses. Many TDI cases have the same model rank with no rule for ordering them, and the function that calculates model rank sometimes returns an error value. Both systems share this scoring logic.

Samuel has rebuilt the function and is preparing a proposal for the business team. No further change will be made until the team responds.

## What we found

**1. Many TDI cases are tied.** Alpha is assigned by sorting cases by model rank and dividing the list into groups. In our Dev check, 455 of 561 open TDI hold file cases had a model rank of 0.03. With no tie rule, the same case can get a different alpha in each system.

**2. The model rank function can return an error value.** It returns -1 when it cannot find a model score, and nothing alerts the team. Samuel also found cases that have a model score and still received -1. The cause of those is not known yet. A case with -1 sorts to the bottom and usually receives an e.

**3. Correcting the function changes some alphas.** In Samuel’s legacy Dev results, some cases move from c to d. Others move up from e to a better letter.

## What is being proposed

| Change | Purpose |
| --- | --- |
| Replace the model rank function with a corrected version | The same input always gives the same result, and cases that now receive an error value or no rank receive a model rank |
| Use priority as the second sort, after model rank | Among cases with the same model rank, priority 99 cases receive the better alpha |
| Add a final tie rule | Give the same order in every system |
| Calculate model rank and alpha in two database views, then update all cases together | Replace the current case-by-case update after the weekly load |

## Decisions needed from the business team

1. **Correction:** should modern use the corrected model rank function, knowing that some alphas will no longer match legacy?
2. **TDI cases:** should tied TDI cases stay as they are, or be ordered by priority?
3. **Final tie rule:** is TIN acceptable? It is the same in every system, but lower TINs would always come first among tied cases.
4. **Missing scores:** should a case with no model score use the average or stay at the bottom?
5. **Legacy:** should legacy receive the same change? If only modern changes, differences from legacy will increase.
6. **Non-TDI cases:** the ticket says non-TDI scores must not change. Is that still required if the corrected function changes them?

## Email to the client: EN-1884

**Subject:** EN-1884: Alpha risk findings and decisions needed

Hi all,

We have found two causes of incorrect or inconsistent alpha scores, and we need your decisions before making further changes.

First, many TDI cases have the same model rank. In our Dev check, 455 of 561 open TDI hold file cases had a model rank of 0.03. The current code has no rule for ordering tied cases, so legacy and modern can give the same case different letters.

Second, the function that calculates model rank sometimes returns -1, which is an error value. Those cases sort to the bottom and usually receive an e. Some of them do have a model score, and we are still looking into why that happens.

Samuel has rebuilt the function and will share the results and a proposal with you. In the first results, some cases move from c to d and others move up from e. The proposal also uses priority to order cases with the same model rank.

We need your decision on these points:

1. Should modern use the corrected function, even though some alphas will no longer match legacy?
2. Should tied TDI cases be ordered by priority?
3. Is TIN acceptable as the final tie rule?
4. Should cases with no model score use the average or stay at the bottom?
5. Should legacy receive the same change?
6. Can non-TDI alphas change if the corrected function gives a different result?

We are holding EN-1884 until we hear from you.

Thank you,\
Santosh

# Part 3. Internal notes: EN-1676 and accrual

## What Samuel explained

| Time | Point | Detail |
| --- | --- | --- |
| 01:56 | Cause | A 99 in Prod against 103 or 105 in Dev is “almost certainly related to accrual” |
| 02:08 | What accrual is | Taxes and fees added when there is a lien. They raise the balance, and the balance raises the priority |
| 02:45 | Model rank | Uses total assessed only. It should be “pretty consistent in general”, but not always |
| 03:13 | Risk and model rank | Neither one feeds the other |
| 04:08 | Where modern sets priority | Modern does not use combo risk. Samuel rebuilt it as a view and a function in the weekly load package under DIAL, in the step that calculates the queue case priority score |
| 05:46 | The rule | 99.02. Samuel first said 99.03, then corrected it |
| 06:01 | How it works | Takes earlier 99s, sums accrual from last week’s TIN summary and passes it to the function. Accrual above 1.5 million and total assessed above 300,000 keeps the 99 |
| 06:38 | Lower environments | Accrual data is not carried over to them |
| 07:31 | Change needed in ENTITY | None. Accrual applies while a case is in the queue. For open cases it is already factored in |
| 08:36 | Case assignment | It is “not going to match” Prod, because no pre-prod environment with accrual was set up |
| 10:31 | Schedule | Accrual is updated Tuesdays at 10:00 AM Eastern |
| 11:56 | Suggestion | Tell Sarah and Eric during UAT that a 99 mismatch is most likely accrual |
| 13:09 | Order | Putting these cases back at 99 should bring the list back in order |

## What this changes

- **No accrual ticket for ENTITY code.** We had planned one. Samuel says no code change is needed on the ENTITY side.
- **SP\_COMBO\_RISK\_ASSESSMENT is not the modern calculation.** Our earlier notes treated it as the modern version. The DIAL weekly load package is the one to read.
- **Dev and Prod inputs are not identical.** We had assumed both load the same files. Accrual is the exception.

## How strong each claim is

| Claim | Status | Basis |
| --- | --- | --- |
| Modern uses the legacy sort rule | Confirmed in code | Legacy sorts by ARANK (priority with alpha), then MODELRANK descending |
| Modern Dev screen order matches its own data | Confirmed | Checked for the tested RO on Dec 29 |
| Model rank and alpha match for the four cases | Confirmed | Legacy Prod, legacy Dev and modern Dev results on Dec 29 |
| Accrual caused the four 99s | Likely, not confirmed | Samuel’s explanation. No accrual amounts seen yet |
| Legacy Dev proves the priority logic matches | Weak | Its risk functions have shown INVALID since a Dec 1 change, so we don’t know when it last calculated risk |
| Legacy and modern screens show the same order | Not confirmed | No same-day Dev screen comparison yet |

## The question the client may raise

**Accrual does not explain everything in the original legacy export.** Within a single alpha, that export did not follow model rank order. On Dec 29, the 99a and 99d rows were in the exact reverse order of modern. Accrual moves cases between priority groups and cannot reorder cases inside one.

The legacy Prod query did follow the expected rule, so the export may have been sorted differently. A same-day screen comparison of legacy Dev and modern Dev for the same RO would settle this. I recommend doing it before EN-1676 is closed.

## Points to confirm with Samuel

1. What are the accrual and total assessed amounts for the four cases in legacy Prod, and were they 99 the week before? This is the check that would confirm the cause.
2. Which table and column hold the accrual amount?
3. Are the limits exactly 1.5 million and 300,000, and is the rule number 99.02? These come from speech in the transcript.
4. Did this week’s accrual update fail or run late? Samuel said “It failed. So production didn’t get accrual until today”, which could be a real event or an example.
5. Does the current legacy code use the same limits as modern?

# Part 4. Internal notes: EN-1884 and alpha risk

## What Samuel shared

| Time | Point | Detail |
| --- | --- | --- |
| 21:15 | Overall view | There may be “an underlying problem” with some of the code in general |
| 21:53 | New queries | Alpha is assigned within each area, case type, grade and file source. Cases are sorted by model rank, then priority score. Results are from legacy Dev |
| 23:00 | Output | Shows the new alpha, the current alpha and the original bucket, so the business team can compare them |
| 23:35 | c to d | The corrected calculation pushes some cases down to d |
| 23:43 | Function | The current function is non-deterministic and sometimes gives incorrect results. Samuel’s version is deterministic |
| 24:20 | -1 values | The original developer did not realize these were errors. Real model ranks were expected |
| 25:08 | e to higher | Cases that are all e today move to a higher bucket |
| 25:28 | TDI -1 values | Some should not be -1. A model score exists, and the reason for the failure is not clear |
| 26:34 | TDI ties | These are a today, and Samuel’s version differs. They are all 0.03, so “they could be right, they could be wrong” |
| 27:28 | Priority as second sort | A higher-priority TDI should get a better alpha when model ranks are equal. Current alpha scoring does not do this |
| 28:14 | Final tie rule | TIN or ROID, still open. The goal is the same output on legacy, modern and any server |
| 28:41 | Missing ranks | Some cases have no model rank today. The rebuilt function gives them one, so they can get an alpha |
| 29:24 | Date | Removed from the function because it had no use |
| 30:12 | Views | One view for hold file model rank and one for alpha score. After the E9 load, update from the view with no row-by-row loop |
| 31:12 | Hold | Wait on the ticket until the business team responds. Samuel does not expect a quick answer |

## How this compares with our findings

| Topic | Our finding | Samuel’s finding | Result |
| --- | --- | --- | --- |
| Ties at 0.03 | 455 of 561 TDI cases, no tie rule | Same problem | Agree |
| Unused date in the function | Can make scoring fail without an alert. Removed in modern Dev | Removed in the rebuilt function | Agree |
| -1 values | 21 of 561 had no model score record | Some cases have a score and still get -1 | New information |
| Second sort | Add TIN, TINTT and TINSID only | Add priority score first | Combine them |
| Scope | TDI only. Non-TDI letters did not change | The rebuilt function may also change non-TDI cases | Needs a decision |

## Analysis and recommendations

**Keep a unique final tie rule.** Priority alone will not break every tie, because many cases can share one priority. I recommend model rank, then priority, then TIN, TINTT and TINSID. ROID cannot be the final rule because many cases share one ROID.

**Priority could bring accrual differences into alpha.** Alpha does not depend on priority order today. If priority becomes the second sort, a case that is 99 in Prod and 105 in Dev could also get a different alpha. Samuel should confirm whether this can happen for hold file cases, since accrual is already factored in for open cases.

**Confirm the sort direction.** 99 is the highest priority but the lowest number. The view must sort priority from low to high for 99 to come first.

**The -1 cases may be a load timing problem.** The model score may have been loaded after alpha was calculated, which would leave a -1 even though the score exists now. This is a theory. Comparing the model score load date with the scoring run date would test it.

**The missing-score rule matters.** The earlier DIAL.calc\_model\_rank gave cases with no score the average, where the current function gives -1. That would add more cases to the 0.03 tie. Check whether the rebuilt function does the same.

**Changing only modern increases the differences.** Our tie rule in modern Dev raised the number of cases that differ from legacy Dev from 137 to 325 of 561. Applying the same rule to both sides gave no differences when calculated.

**Acceptance criteria need another look.** The ticket allows no differences of three or more buckets and no non-TDI changes. A corrected function may not meet either limit when compared with legacy.

## Current state of our fix

- The TIN tie rule and the date removal are in modern Dev only.
- They should stay out of Test while the ticket is on hold.
- The 4,008 differences reported between modern Test and legacy Dev are still not explained.
- If Samuel’s version is approved, it would replace our change to the function. The tie rule would still be needed.

# Part 5. Action items

| Action | Owner | Ticket | Source |
| --- | --- | --- | --- |
| Send the client the accrual summary | Santosh | EN-1676 | Agreed on the call |
| Get accrual and total assessed amounts for the four cases | Samuel or Diane, to be asked | EN-1676 | Suggested |
| Capture legacy Dev and modern Dev screens for the same RO on the same day | Santosh | EN-1676 | Suggested |
| Send Santosh the alpha comparison results | Samuel | EN-1884 | Agreed on the call |
| Add TIN ordering to the alpha output | Samuel | EN-1884 | Offered on the call |
| Send the proposal to the business team | Samuel | EN-1884 | Agreed on the call |
| Check how long model rank and alpha scoring take in modern today | Santosh | EN-1884 | Agreed on the call |
| Hold the ticket until the business team responds | Santosh | EN-1884 | Agreed on the call |
| Agree with Samuel on who sends the EN-1884 email, and when | Santosh | EN-1884 | Suggested |


```
Hi Sara and Eric,

I reviewed the scoring differences between legacy and modern with Samuel. Here are our findings, and four things we need from you on EN-1676.


SUMMARY

- EN-1676 (High Priority order): the priority differences come from four cases. The most likely cause is accrual data, which legacy Prod has and Dev and Test do not. We have not found a problem in the modern sort.
- EN-1884 (alpha scores): we found the cause of the TDI differences we checked in Dev. The ticket is on hold while Samuel prepares a proposal for the business team.


EN-1676: PRIORITY DIFFERENCES

What we compared
For the RO we tested, four cases have a different priority:

- Case 1: 99a in legacy Prod, 105a in modern Dev
- Case 2: 99b in legacy Prod, 103b in modern Dev
- Case 3: 99c in legacy Prod, 103 or 105 with alpha c in modern Dev
- Case 4: 99d in legacy Prod, 103 or 105 with alpha d in modern Dev

Model rank and alpha are the same in both systems for all four. Only the priority number differs. That moves these cases lower in the modern Dev list, and the rows around them shift too.

Why accrual is the likely cause
When a case has a lien, extra taxes and fees (accrual) are added to its balance. A case that was already priority 99 stays at 99 when its accrual is above about $1.5 million and its total assessed amount is above about $300,000. Dev and Test do not receive accrual data, so a case there cannot meet this rule and gets its next priority, such as 103 or 105. Model rank does not use accrual, which is why it still matches.

Why we believe modern is on track
- Modern uses the same sort rule as the legacy code: priority and alpha first, then model rank from highest to lowest.
- Model rank and alpha match between legacy Prod and modern Dev, including for these four cases.
- The four priority values are the only differences we found between the legacy Prod query results and modern Dev for this RO.
- The accrual rule is already part of the modern weekly priority calculation. It has not been tested with real accrual data, because Dev and Test have none.

What is still open
- We have not yet checked the accrual amounts for these four cases, so accrual is the likely cause and not a confirmed one.
- We still plan to compare the legacy Dev and modern Dev screens on the same day to confirm the row order. Accrual would not explain a different order among cases with the same priority and alpha.

What to expect during UAT
Dev and Test will not always match Prod on priority. Accrual is also updated on Tuesdays at 10:00 AM Eastern, so the day of a comparison can change the result.

- If a case is 99 in legacy Prod and 103, 105 or similar in Dev or Test, and model rank and alpha match, it is probably accrual.
- If anything else differs (model rank, alpha, or a priority where neither side is 99), please report it. Accrual does not explain it.

What we need from you
1. Can you help us arrange a check of the accrual and total assessed amounts for the four cases in legacy Prod?
2. Do you agree that differences matching the accrual pattern above can be recorded as probable accrual differences and not as defects?
3. When you check the sort order, can you compare legacy and modern in the same environment on the same day?
4. Is a test environment with accrual data possible, so that this rule can be fully tested?


EN-1884: ALPHA SCORES (STATUS ONLY)

Alpha is assigned by sorting cases by model rank and dividing the list into groups. We found two weaknesses in the current scoring code, which legacy and modern share:

- Many TDI cases are tied. In our Dev check, 455 of 561 open TDI hold file cases had the same model rank, 0.03. The code has no rule for ordering ties, so the same case can get a different letter in each system.
- The model rank function sometimes returns -1, an error value, and nothing alerts the team. Those cases sort to the bottom.

Samuel has rebuilt the function and will share a proposal with the business team, including the decisions needed. We are holding EN-1884 until the team responds, so there is nothing for you to do on it today.


Please let me know if you see any of this differently, or if you have other examples we should review. I'm happy to set up a short call.

Thank you,
Santosh
```
