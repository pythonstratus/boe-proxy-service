Subject: Updated AED audit spreadsheet (Dec 2 review changes): walkthrough and notes for Himesh

Hi Jaya,

Thanks for today's review. I've made the changes we discussed, and the updated workbook is attached (USPS_AED_Requirements_Stakeholder_Responses_Updated_Dec02_Review.xlsx). In case it helps, feel free to show the Executive View to Himesh in your call tomorrow. Below are a short walkthrough and some talking points so you can get familiar with the changes quickly.

WHAT I WORKED ON
- Split "Validated" into Accepted (the field must be filled in, or only its length is checked) and Validated (the value itself is checked: format, a code list, or a source like AMS). Every cell has been re-scored.
- Relabeled Pub 199 as "Pub 199 SSF 2.0" and added the record types (D3/D4, G1/G2 or both).
- Linked the Gaps tab to the Executive View: open gaps per system, and gap IDs per element.
- Reworked the Gaps tab: Draft status, rating, gap level, reviewer comment columns for you and Kurt, and a question log.
- Updated the Validation Legend with your examples, and added SHIP and Label Broker as "Not surveyed" columns.

HOW TO WALK THROUGH IT (about 10 minutes)

1. Executive View
- Start with the yellow box at the top: the grid covers only the 24 ITMATT elements, and N/A or blank doesn't mean "no issues."
- The tiles: 14 of 123 answered items are Validated (11%), 37 are Accepted only, and 61 are a plain "Yes" we still need to confirm with each team.
- In the grid, the "Pub 199 SSF 2.0 (records)" column shows which records hold each element.
- The row under the grid, "Open gaps logged for each system," is the link to the Gaps tab (for example GSS 2, EMAS 13, PostalOne 8). The last column lists the gap IDs for each element.
- Further down: notes (PostalOne, RSS/CBPMAN, scope), the system scorecard, two charts and the mandatory elements table.

2. Gaps Identified
- All open gaps are marked Draft. Filter on "Gap level" (Element, System, Process) or "Element row(s)" to narrow them down.
- The Rating column (Green / Yellow / Red) is blank for you first, then Kurt; we can force-rank at the end.
- Your comments go in "Reviewer comments: Jay" at the right end, with Kurt's column next to it.
- The question log starts after G-28: Q01 is truncation (Kurt's point), Q02-Q03 are the CBPMAN split, Q04 is Web Tools vs EMAS, Q05 is SBP and Q06 is the PTR error files.

3. Validation Legend
- Levels 0-4 with your examples ("ABCD", ZIP 99999 and "999ccc111", "Johnson and Johnson").
- Cell C11 sets where Validated starts. It's set to 3 (format), so length-only checks count as Accepted. Changing that one cell updates every view.

4. Validation Levels (new tab, replaces Interview Updates)
- Shows the level behind each cell and where it came from: the EMAS interview, or my reading of the team's own answer wording. Everything is marked "To confirm."

5. System Report Card
- Pick a system in the yellow cell. It now also lists that system's open gaps and open questions, so it doubles as interview prep.

6. Pub 199 SSF 2.0 Mapping
- New "Record set" column (D, G or both). Kurt's point about moving from D3/D4 to G1/G2 is logged as G-28.

TALKING POINTS FOR HIMESH (if you show it)
- "We've tightened what 'validated' means. Most systems only check that a field is filled in, and sometimes its length. That's acceptance, not validation: a sender name of 'ABCD' or a ZIP of 99999 goes straight through."
- "On that stricter definition, only about 1 in 10 answered items is truly validated today. Another 61 are a plain 'Yes' that we're confirming with each team, so this number may move."
- "The grid only covers the ITMATT data elements. Some of the biggest issues are about whole systems or processes, like PostalOne invoicing international mail without any item-level data. Those are counted under the grid and detailed on the Gaps tab."
- "We're measuring against Pub 199 SSF 2.0. Kurt pointed out that the older D3/D4 records can't carry complete customs data (much shorter description and HS fields than G1/G2), so moving shippers to G1/G2 is logged as a gap."
- "It's all still draft. Gaps get confirmed with each system team and rated by Kurt before anything is final. SHIP and Label Broker are next to survey."

WHERE I NEED YOUR INPUT
- Is level 3 the right line for Validated, or should length-only checks count as Validated too?
- PostalOne: I followed your suggestion (N/A with a header note, and its gaps shown in the gap row). Vlad would prefer red if PostalOne should be validating data. Your call with Kurt.
- Q03: which API do CBPMAN's current answers describe? Once I know, I'll split the column.
- Q04: are Web Tools and EMAS separate systems?

Still pending: PostalOne's questionnaire answers, which I'll add once we get the file. As agreed, I'll share the workbook view-only with others and take feedback by email.

Happy to walk through it together before your call if that's easier.

Thanks,
Santosh
