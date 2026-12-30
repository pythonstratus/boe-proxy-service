**Subject:** EN-1676: Priority differences between legacy Prod and modern Dev

Hi Sara and Eric,

I reviewed the High Priority differences for EN-1676 with Samuel. They come from four cases. The most likely cause is accrual data, which legacy Prod has and Dev and Test do not. We have not found a problem in the modern sort.

Below are our findings and four things we need from you.

## What we compared

For the RO we tested, these four cases have a different priority:

| Case | Legacy Prod | Modern Dev | Model rank | Alpha |
|---|---|---|---|---|
| Case 1 | 99a | 105a | Same | Same |
| Case 2 | 99b | 103b | Same | Same |
| Case 3 | 99c | 103 or 105, alpha c | Same | Same |
| Case 4 | 99d | 103 or 105, alpha d | Same | Same |

Only the priority number differs. That moves these cases lower in the modern Dev list, and the rows around them shift too.

## Why accrual is the likely cause

When a case has a lien, extra taxes and fees (accrual) are added to its balance. A case that was already priority 99 stays at 99 when it meets both of these limits:

| Amount | Limit to stay at 99 | Available in legacy Prod | Available in Dev and Test |
|---|---|---|---|
| Accrual | Above about $1.5 million | Yes | No |
| Total assessed | Above about $300,000 | Yes | Yes |

Without accrual data, a case in Dev or Test cannot meet this rule. It gets its next priority, such as 103 or 105. Model rank does not use accrual, which is why it still matches.

## Why we believe modern is on track

| Check | Result | Status |
|---|---|---|
| Sort rule | Same as the legacy code: priority and alpha first, then model rank from highest to lowest | Confirmed in code |
| Model rank and alpha | Same in legacy Prod and modern Dev, including for the four cases | Confirmed |
| Other differences for this RO | None found between the legacy Prod query results and modern Dev | Confirmed |
| Accrual rule in modern | Already part of the weekly priority calculation | In the code, not tested with real accrual data |
| Accrual amounts for the four cases | Not checked yet | Open |
| Row order on the legacy Dev and modern Dev screens, same day | Not compared yet | Open |

## How to read differences during UAT

Dev and Test will not always match Prod on priority. Accrual is also updated on Tuesdays at 10:00 AM Eastern, so the day of a comparison can change the result.

| What you see | What it likely means | What to do |
|---|---|---|
| Legacy Prod is 99, Dev or Test is 103, 105 or similar, and model rank and alpha match | Probably accrual | Record it as a probable accrual difference and confirm the accrual amount in legacy Prod |
| Priority differs and neither value is 99 | Not explained by accrual | Report it |
| Model rank or alpha differs | Not explained by accrual | Report it |
| Same priority, alpha and model rank, but a different order | Not explained by accrual | Report it with same-day screenshots from both systems |

## What we need from you

1. Can you help us arrange a check of the accrual and total assessed amounts for the four cases in legacy Prod?
2. Do you agree that differences matching the first row above can be recorded as probable accrual differences and not as defects?
3. When you check the sort order, can you compare legacy and modern in the same environment on the same day?
4. Is a test environment with accrual data possible, so that this rule can be fully tested?

Please let me know if you see any of this differently, or if you have other examples we should review. I'm happy to set up a short call.

Thank you,
Santosh
