# Task: Let a same-group Acting Manager switch between their RO and Acting Manager roles

You're helping me debug and implement a change to roles and permissions in our Entity modernization app. Read this whole prompt and the attached screenshots before you touch any code. If `AGM_ELevel7_Handoff.md` (our Dec 1 notes) is available to you, read it too. The parts you need are repeated here.

**Sources:** Dec 2, 2026 call with Nicole (business SME); Santosh and Ranjitha are the developers. Timestamps like `[05:47–08:16]` point into that transcript. It was auto-transcribed, so a few terms are my best guess and are flagged.

---

## 1. Where we are (already implemented, do not break)

- **Change Role reads ELEVEL from the selected assignment record**, not from the Org-level dropdown (which used to force Employee = 8 and Group = 6). It never writes ELEVEL back to the database.
- **Acting Manager** (stored ELEVEL 7) gets **Group Manager scope (level 6)** for the group, which is the first 6 digits of the ROID (`22061789` → group `220617`).
- **The cross-group case works.** A user who is an RO in one group (ROID A) and Acting Manager in another group (ROID B) has **two records** and can switch between them in the top-menu role switcher with no issues `[00:12–00:35]`.

---

## 2. The problem

### 2.1 Same-group RO + Acting Manager has only one record
An RO who is temporarily made Acting Manager **for their own group** keeps the same assignment number. In ICS **only the title changes** `[05:31–08:16]`. After the nightly extract there is still **one employee record with one ROID** `[00:35–00:59, 15:19]`:

| Field | Value on that one record |
|---|---|
| ROID | Unchanged (the test user's number appears to end in `03`) |
| Employee type | RO |
| Title | Acting Manager |
| Position type | Y |
| ELEVEL | 7 |

Ranjitha called the table "1N term" / "entire" in the transcript. It's probably the employee table (ENTEMP or similar), so **confirm the real table name**.

### 2.2 Current behavior (bug)
- With title = Revenue Officer, the user lands at RO level and everything works `[01:39–02:04]`.
- After the title changes to Acting Manager, the role switcher only offers **Acting Manager**. "Now I cannot go back to being an RO" `[02:34]`.
- Ranjitha's question, which is the core of this task: **"How will we achieve showing both, when there is only one database record?"** `[22:27]`

### 2.3 Expected behavior (Nicole, backed by her Legacy screenshot)
The same ROID gives **two options in the top-menu role switcher**:

| Option | Level | What the user gets |
|---|---|---|
| **Revenue Officer** | 8 | Their own casework only: inventory, module, activity, time and employee views for themselves. No Change Access, no Case Assignment, no weekly time verification. |
| **Acting Manager** | Group, shown as **6** in Legacy | Everything a Group Manager gets for that group: weekly time verification, GM Case Assignment, and inventory, module, activity, time and employee views for **everyone in the group**. **Change Access** is available so they can drill down to another RO. |

The user can switch **both ways, as often as they like**. Nothing in the database changes when they do.

### 2.4 Second bug seen on the call: Case Assignment shows the user themself
As Acting Manager in Case Assignment, Ranjitha can still see herself. Nicole pointed at **two rows ending in `03`** `[08:36–09:56]`. Expected: the logged-in acting manager **never sees themself** in Case Assignment, because they can't route cases to themselves (checks and balances). They still see **everyone else**, and every other manager function works `[09:59]`. Also check **why there are two rows**: duplicates from a join, or two role records for the test user.

---

## 3. Business rules from Nicole (Dec 1–2)

| # | Rule | Source |
|---|---|---|
| B1 | **The title drives access.** The title on the assignment comes from the ICS employee/parameter table and controls the access level in Entity. Making an RO acting manager in their own group changes **only the title**: not the assignment number, not the type, nothing else. | `[05:31–08:16]`, `[11:10]` |
| B2 | **Title = Revenue Officer means no level choice.** The user goes straight into their own cases at RO level. "If you're just an RO, you're not given an option to change your level." | `[05:47–08:16]`, `[16:49–20:26]` |
| B3 | **Title = Acting Manager means two access levels on the same ROID:** RO (8) and group (6). "They will have two options." | `[05:47–08:16]`, `[11:10]`, `[16:49–20:26]` |
| B4 | **Switching between RO and Acting Manager happens in the top-menu role switcher, not in Change Access.** Change Access is only for going *down* a level to look at another person's information. | `[08:16–08:36]`, `[14:15]` |
| B5 | At **RO level (8)**, all views show only the user's own data. No manager screens. | `[16:49–20:26]` |
| B6 | At **group level (6)**, they get weekly time verification, GM Case Assignment and group-wide views, and Change Access becomes available. | `[16:49–20:26]` |
| B7 | **As Acting Manager, Case Assignment hides the user themself.** Everyone else shows and every other manager function works. Nicole is about 90% sure Legacy does this in code, and she's trying to get a screenshot from a real acting manager. | `[08:36–10:39]` |
| B8 | A title change arrives through the ICS extract and **takes effect the next day** (about 24 hours). | `[05:47–08:16]`, `[11:10]` |
| B9 | **Scope is Acting Manager only.** Out of scope for this story: acting territory manager, IQA (ICS quality analyst), secretaries and territory secretaries, and the other ICS titles. Don't implement them, and don't break whatever they do today. | `[11:10–13:53]`, `[21:52–22:13]` |

**How Legacy models it (Nicole's screenshot `[16:49–20:26]`):** an RO has assignment numbers (she says "T-sign") in three groups: 34, 11 and 12. Entering group 34 with `27153423` shows a **level field with two choices, 6 (group) or 8 (RO)**. The assignment number stays the same and only the level changes. She gets the choice because her ICS title for that group is Acting Manager. For an assignment where she is only an RO, there is no level field and she goes straight in at RO level.

---

## 4. What I need you to do

### Step 1: Investigate and report (no code changes yet)
1. **Role switcher.** Find how the top-menu role switcher builds its list of options. I expect one option per employee record or ROID. Find the **key** each option uses in the UI, the API payload and the session. Is it the ROID, a record ID or something else?
2. **Change Role service.** Find where the session level and scope are set when an option is chosen. Yesterday's fix reads ELEVEL from the selected record. **I suspect this is exactly where an RO option would collapse back to 7**, so check how it would handle two options that share one record.
3. **Fields.** Find which table and columns hold employee type, title, position type and ELEVEL, and where the code reads them.
4. **Data comparison.** Query these records side by side: (a) the same-group Acting Manager record, (b) a **cross-group** Acting Manager record, (c) a plain RO record. For each, show ROID, SEID, employee type, title, position type and ELEVEL. **I especially need to know whether a cross-group Acting Manager record also has employee type = RO**, because that decides how we tell the two cases apart (see O1).
5. **Case Assignment.** Find how it builds its employee list, why the logged-in user appears, and why they appear **twice**.
6. **Report back:** root cause, files involved and a proposed design. **Wait for my OK before implementing.**

### Step 2: Implement (after my OK)
- **Derive the options; don't store them.** A record with **employee type = RO and title = Acting Manager** yields **two options with the same ROID**: Revenue Officer (level 8) and Acting Manager (group scope, effective level 6). Every other record keeps its current behavior.
- **Don't insert a second row or edit the extracted record.** ICS owns that data, and the nightly extract would overwrite or clash with it. If you think a stored row really is needed, explain why and wait for me.
- **Put the allowed-levels logic in one place,** e.g. `getAllowedAccessLevels(record)`. The switcher, the Change Role service and the server-side authorization checks should all call it so they can't drift apart.
- **Make the option key include the level** (e.g. `ROID + level`) everywhere: dropdown value, API payload and session. The ROID alone is no longer unique.
- **Validate the level on the server.** It must be in the record's allowed levels. Never trust a level the client sends: an RO-only record must not be able to ask for 6.
- **Keep yesterday's rule:** switching never writes to the employee record.
- **Change Access** is available only at group level, never at RO level.
- **Case Assignment:** exclude the logged-in user. Match on whatever identifies the *person* in that list (SEID is probably safest, since the same person can hold more than one ROID), and fix the duplicate rows.
- **Label the active role in the top menu** so it's obvious which one the user is in, e.g. "Revenue Officer: 22061703" vs "Acting Manager: Group 220617". This is a suggestion; check it against the existing UI patterns.

### Step 3: Test
Add automated tests for the cases in Section 6 wherever the code allows, run them, and report:
- the results
- which cases need manual testing
- which cases are still blocked on an open question

---

## 5. Open questions: don't decide these, flag them back to me

| # | Question |
|---|---|
| **O1** | **Should a cross-group Acting Manager ROID also offer an RO-level (8) option?** Legacy appears to offer 6 and 8 for *any* assignment titled Acting Manager. But in a group where they only act, the person has no casework, so an 8 option there would be empty. Check the data (Step 1.4) and tell me what each approach would do. |
| **O2** | Which exact title values count as "Acting Manager" for this story? Is Long-Term Acting Manager included? On Dec 1 Nicole said long-term gets the same access. |
| **O3** | Which option should be the **default at login** when a record has both? Legacy has the user pick the level when entering. |
| **O4** | Position type (Y, L, B and so on) is still **unconfirmed**. Don't base the new logic on it unless the existing code already does. |
| **O5** | The Case Assignment self-exclusion is about 90% certain. Nicole is getting a screenshot from a real acting manager to confirm it. |

---

## 6. Test cases for this change

| ID | Setup | Steps | Expected |
|---|---|---|---|
| S-01 | One record: type RO, title Acting Manager, ELEVEL 7, position Y | Log in and open the role switcher | **Two options:** Revenue Officer and Acting Manager, with the same ROID |
| S-02 | Same as S-01 | Pick Revenue Officer | Inventory, module, activity, time and employee show **only the user's own** data. No Case Assignment, weekly time verification or Change Access. |
| S-03 | Same as S-01 | Pick Acting Manager | Group-wide views, weekly time verification, Case Assignment and End of Month all work; Change Access is available |
| S-04 | Same as S-01 | Switch AM → RO → AM → RO and query the DB after each switch | The record is unchanged (type RO, title Acting Manager, ELEVEL 7, position Y). **No rows are inserted.** |
| S-05 | Same as S-01 | As Acting Manager, open Case Assignment | **The user is not listed.** Everyone else in the group is. No duplicate rows. |
| S-06 | Title = Revenue Officer | Log in | **No level choice and no Acting Manager option.** The user goes straight to their own cases. |
| S-07 | Cross-group: RO in group A plus Acting Manager in group B (two ROIDs) | Switch both ways | **Works exactly as before** (regression check); behavior for O1 as decided |
| S-08 | Title = Revenue Officer | Send the change-role API call with level 6 or the Acting Manager key | **Rejected by the server** |
| S-09 | Same as S-01 | Simulate an ICS revert of the title to Revenue Officer plus the extract, then log in | The Acting Manager option is gone and the user lands at RO |
| S-10 | Same as S-01 | At Acting Manager, use Change Access to drill into another RO; then switch to Revenue Officer | The drill-down shows that RO's data. At RO level, Change Access isn't available. |
| S-11 | Same as S-01 | Switch roles, then refresh the browser or restart the service | The active role and scope persist correctly; the label matches the scope |
| S-12 | Other titles (territory manager, IQA, secretary), if any exist in the test data | Log in | **Behavior unchanged** from before this change (they're out of scope) |

---

## 7. Screenshot guide (attached separately)

| # | Screenshot | What to take from it |
|---|---|---|
| SS1 | **ICS employee/parameter table for an RO** (from Dec 1). The current title "Revenue Officer" sits above a red box; the red box is the title dropdown set to "Acting Manager". | Only the **title** changes; the assignment number and everything else stay the same (B1). |
| SS2 | **Legacy entry screen** from Nicole's training deck. An RO with assignments in groups 34, 11 and 12; for `27153423` the level field (red box) is set to 6 or 8, and the menu on the right changes with it. | This is the target behavior (B3, B5, B6). At 8: own inventory, module, activity, time and employee. At 6: adds weekly time verification and GM Case Assignment, makes every view group-wide, and unlocks Change Access. |
| SS3 | **ICS title list** (Acting Territory Manager, IQA / ICS ENT, IQA Manager, secretary and so on), if attached | Context only. **Out of scope** (B9). |
| SS4 | **Our Entity top-menu role switcher** after the title change | Shows only Acting Manager, with no way back to RO (the bug). |
| SS5 | **Our Case Assignment** as Acting Manager | The user's own row(s) ending in `03` are visible (the bug). |
| Pending | **A real acting manager in Legacy Case Assignment**, from Nicole | Confirms the self-exclusion (O5). |

Some screenshots may differ from these descriptions or be missing. Tell me if so instead of assuming.
