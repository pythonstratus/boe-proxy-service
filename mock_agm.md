There are three files now, and this prompt uses all three. The Dec 3 design brief and the Dec 2 prompt are the two main ones. The Dec 1 handoff adds the background and the regression tests. Paste this into Claude Code:

```text
I need your help with the Acting Manager (AGM) dual-role work in this repo. The context is in three
files in docs/agm/. Read all three, plus the screenshots, before opening any code:

1. @docs/agm/AGM_ChangeRole_Popup_Design_Brief.md (Dec 3): the UI task. The Change Role pop-up
   for users who are both RO and Acting Manager on ONE assignment. Latest decisions.
2. @docs/agm/AGM_SameGroup_RoleSwitch_Prompt.md (Dec 2): the back-end task. Offer level 6 (group)
   and level 8 (RO) on that one record, validate on the server, and hide the user from Case Assignment.
3. @docs/agm/AGM_ELevel7_Handoff.md (Dec 1, with Dec 2–3 updates at the top): business rules,
   earlier fixes and regression tests.

If the files conflict, the newer one wins: Dec 3 over Dec 2, Dec 2 over Dec 1. The files contain
their own prompt and step sections. Treat those as reference and follow the plan below instead.

PHASE 1: Understand and investigate (no code changes)
a. Summarize the problem and the agreed rules in 6–8 bullets so I can confirm you've got it.
b. Do the investigation in Dec 2 Step 1: how the role switcher builds its options and what key it
   uses, where the Change Role service sets the level, which ENTEMP columns hold type/title/ELEVEL,
   and why Case Assignment shows the user (twice).
c. Do the pop-up investigation in Dec 3 Section 0, step 2: which component it is, which framework,
   how the dropdown is populated, and what the submit sends.
d. Compare these records side by side: a same-group AGM, a cross-group AGM, a plain RO, and
   25011548 and 27153423 if they're in our data. If you can't query the database, give me the SQL.
e. Report back the root cause, the files involved, and your proposed design for the back end and
   the UI.

PHASE 2: Mock-ups (no back-end changes)
Mock up Option B and Option C from the Dec 3 brief, Section 4, using our existing components and
the sample data in its Section 7. Show me screenshots, or a Storybook story if we have Storybook.
Then STOP and wait for me to pick one.

PHASE 3: Implement (after I pick)
Build the back end first, then the UI. Put the allowed-levels logic in one shared function.
Then run these tests:
- Dec 3 brief, Section 7 (D3-*)
- Dec 2 prompt, Section 6 (S-*)
- Handoff TC-01 to TC-06, as the regression set
Report the results, which cases need manual testing, and which are blocked.

Guardrails:
- Switching roles never writes to ENTEMP or inserts rows. It changes the session only.
- The server validates the requested level. Never trust a level sent by the client.
- Change Access is visible only at level 6.
- Don't implement other titles (territory manager, IQA, secretary).
- Don't decide the open questions (brief Section 8, Dec 2 Section 5, handoff Section 7). List them
  back to me in one table, noting which phase each one blocks.
- Don't commit or push unless I ask.

Screenshots come in two sets: SS1–SS5 (Dec 2 prompt, Section 7) and SS-A–SS-G (Dec 3 brief,
Section 9). If any are missing or look different from the descriptions, tell me instead of assuming.

Start with Phase 1.
```

You can turn on plan mode in Claude Code before pasting (Shift+Tab cycles to it). Then it can't edit files during Phases 1 and 2 even if it jumps ahead.

If you'd rather give it only two files, leave out the handoff. You'd lose the regression tests (TC-01 to TC-06) and the Dec 1 business rules, so I'd keep all three.
