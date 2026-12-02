Yes, give it both files, but they do different jobs. `AGM_SameGroup_RoleSwitch_Prompt.md` is the task. `AGM_ELevel7_Handoff.md` is yesterday's background: the rules, the earlier fixes and the regression tests. Save both somewhere in the repo, for example `docs/agm/`, and put the screenshots in `docs/agm/screenshots/`. Name the screenshots SS1 to SS5 to match the guide in Section 7 of the prompt file. Then paste this into Claude Code:

```text
I need help debugging and implementing a roles-and-permissions change in this repo. Two files have the context:

1. @docs/agm/AGM_SameGroup_RoleSwitch_Prompt.md: THIS IS THE TASK. Follow it.
2. @docs/agm/AGM_ELevel7_Handoff.md: background from Dec 1 (business rules, earlier fixes, test cases). Use it for context. If anything conflicts, the task file (Dec 2) wins.

Screenshots are in docs/agm/screenshots/, named SS1–SS5 to match Section 7 of the task file.

How to work:
- Read both files and the screenshots before opening any code.
- Start by summarizing the problem in 5–6 bullets so I can confirm you've got it right.
- Then do Step 1 (investigate) and report: root cause, files involved, the data comparison from Step 1.4, and your proposed design. Don't change any code until I say go.
- If you can't query the database, write the SQL for Step 1.4 and I'll run it.
- Don't decide the open questions (O1–O5 in the task file, Q1–Q10 in the handoff). Bring them back to me.
- Don't modify the extracted employee record or insert rows, and don't implement other ICS titles (territory manager, IQA, secretary).
- Yesterday's fixes are already in place. Treat handoff test cases TC-01 to TC-06 as the regression set and don't break them.
```

If you'd rather not save the screenshots as files, paste them straight into the Claude Code chat and say which one is SS1, SS2 and so on.

Your computer is linked to this chat now, so I can put both files into your repo's `docs/agm/` folder for you if you tell me where the repo is.
