# AGM (Acting Group Manager, ELEVEL 7): Session Notes, Business Rules, Diagrams and Test Cases

**Source:** "AGM Role Configuration" transcript, Dec 1, 2026 (Minutes AI)
**Participants:** Santosh (developer, Speaker B), Ranjitha (developer/tester, Speakers A and D; the transcriber split her into two speakers), Nicole (business SME and entity analyst, Speaker E)
**Also mentioned:** Eric, Sarah and Brian Russell (other SMEs). Speaker C (Nick) was an unrelated phone call.
**Note:** This was an auto-transcript. Garbled spots are marked *(unclear)*. Timestamps like `[43:13]` or `[1:05:04]` point back into the transcript.

---

## Update, Dec 2, 2026 (call with Nicole: "AGM Role Switching")

- **The cross-group case works.** RO in one group plus AGM in another means two ROIDs, and the user switches between them fine.
- **The same-group case is the remaining gap.** An RO made acting manager in their own group still has **one record** (type RO, title Acting Manager, ELEVEL 7, position Y), so the switcher only offers Acting Manager and the user can't get back to RO.
- **Decided with Nicole:**
  - Switching between RO and Acting Manager happens in the **top-menu role switcher**.
  - **Change Access** is only for drilling down to another person.
  - The same ROID offers **level 8 (own cases)** and **level 6 (group)**, matching Legacy.
- **Answers Q4; partly answers Q3** (for acting managers; the entity-staff question is still open).
- **Scope:** Acting Manager only. Territory manager, IQA, secretaries and the other ICS titles are out of scope.
- **Case Assignment:** it still showed the logged-in AGM (two rows ending in `03`), which must be fixed (R5).
- **Prompt for this work:** `AGM_SameGroup_RoleSwitch_Prompt.md`.

## Update, Dec 3, 2026 (Santosh + Ranjitha: "Dual Role Configuration")

- **Detection rule agreed:** employee **type = R** and **title = Acting Manager** means Change Role offers **level 6 (group) or 8 (RO)** on the same assignment. It's a switch, not "add a role".
- **Change Access** is hidden at RO level.
- **The UI control isn't chosen yet.** The options are a checkbox, level radios (recommended) or a flattened dropdown. Santosh is prototyping one.
- **New conflict:** Nicole's Legacy example `27153423` has position type **B** but title Acting Manager. This conflicts with R11 (B = no access); see Q1.
- **Real dual-role example from Eric:** `25011548`. `25011105` reverted overnight, which shows titles change daily.
- **Brief for this work:** `AGM_ChangeRole_Popup_Design_Brief.md`.

---

## 0. Handoff prompt (paste this into the other session along with the rest of this file)

```text
I'm continuing work on the Acting Group Manager (AGM, ELEVEL 7) role and permissions issue in our
Entity modernization app. Everything we know is in the document below: what we found in local testing
on Dec 1, 2026, what our business SME Nicole told us, the business rules distilled from that,
diagrams, open questions, and test cases.

Ground rules:
- Treat Section 5 (Business rules) as the requirements, at the confidence level shown on each rule.
- Anything marked OPEN is undecided. Do not invent an answer. List it back to me as a question.
- Section 6 is our own analysis, not something Nicole said. Verify it against the code before acting on it.

What I need, in order:
1. Read the whole document before touching code.
2. Find the Change Role service and confirm Santosh's fix holds: the session ELEVEL must come from
   the SELECTED assignment/profile record, never from the Org-level dropdown (Employee = 8, Group = 6),
   and Change Role must never write ELEVEL back to any role or assignment row.
3. Find where the views (case, module, employee/time, inventory, Case Assignment, End of Month,
   weekly time verification) build their filters from level + value. An ELEVEL 7 session must get
   Group Manager (ELEVEL 6) scope for the group = first 6 digits of the assignment number
   (22061789 -> 220617), and nothing outside that group.
4. Find how Case Assignment builds its employee list and make sure a user who is in as manager or
   acting manager never sees their own assignment there.
5. Map the test cases in Section 10 to automated tests where the code allows. Tell me which ones need
   manual or UAT testing.
6. Report back: files changed, what you verified, and what's still blocked on open questions.
```

---

## 1. Glossary (as the terms were used in the session)

| Term | Meaning |
|---|---|
| **AGM** | Acting Group Manager. Also called acting manager, long-term acting manager or acting group manager. |
| **ELEVEL** | Employee level on the role/assignment record. Values discussed: **0 = National, 6 = Group Manager, 7 = Acting Group Manager, 8 = Employee / Revenue Officer**. Other levels exist but didn't come up. |
| **Assignment number (ROID)** | 8 digits, e.g. `22061789`. The first 6 digits are the group (`220617`) and the last 2 are the person's slot. A Group Manager's slot ends in `01` (`22061701`). |
| **Group code** | 6 digits, e.g. `220617` ("group 17") or `220616` ("group 16"). |
| **RO** | Revenue Officer (ELEVEL 8). Has their own cases. |
| **Profile / title** | The role attached to an assignment number in ICS (e.g. Revenue Officer, Acting Manager). Changing the title changes what the number can do. The number itself stays the same. |
| **ICS** | The upstream system where assignment numbers and profiles/titles are maintained. It is extracted to Entity daily. |
| **Legacy** | The current production Entity system. |
| **Change Role** | Entity screen for switching the active role/profile (Org level, then profile, then value). |
| **Change Access** | Entity screen listing people in the group, so a manager can drill into a specific assignment. |
| **Position type** | Column on the assignment record. Values seen: N, Y, T, L, B. Records also have a separate "type" column (F and R seen). **The meanings aren't confirmed** (see Q1). |
| **SEID** | User identifier used in the test query. |

---

## 2. What we found before Nicole joined `[00:00–47:55]`

### 2.1 Bug 1: switching to AGM overwrote ELEVEL in the database (fixed locally)

- **Setup:** Ranjitha's test user had three role records: Revenue Officer (ELEVEL 8), Acting Manager `22061789` (ELEVEL 7) and National (ELEVEL 0) `[13:27, 16:26]`.
- **Repro:** In Change Role, pick Org = **Employee**, profile = Acting Manager, value = `22061789`. The AGM record's ELEVEL in the DB changed from **7 to 8** `[02:02, 04:53, 17:24]`.
- **The overwrite persisted.** After switching to National (session ELEVEL 0), the AGM record stayed at 8 `[18:23]`.
- **The Group path also corrupted it.** Picking Org = **Group** with the 6-digit `220617` changed the AGM record from **7 to 6** `[26:08–27:05]`. Ranjitha's reading: depending on the dropdown, the AGM "can be a manager also, and ... employee as well" `[27:10]`.
- **It wasn't caching.** After a manual reset to 7, a restart and refresh kept the value at 7 `[03:13–04:52]`.
- **Root cause (Santosh):** in the code, the Org level drives ELEVEL. "Employee is eight", and the AGM value is an 8-digit ROID, so it landed on 8 `[09:32–11:12, 21:31–22:40]`.
- **Fix (Santosh, local build):** "derive the E level from the selected assignment instead of using the drop down" `[27:50]`. The changes are in the Change Role service `[14:32]`.
- **Verified:** National, then Employee / Acting Manager `22061789`. The DB stayed at **7** `[42:36–43:13]`.
- **Not yet re-tested:** the Group path (7 to 6) after the fix.

### 2.2 Issue 2: AGM views show nothing (OPEN)

- After the fix, as AGM, Case Assignment and the views showed nothing "that is supposed to show" `[43:29–44:03]`.
- Santosh confirmed the views receive **level 7 and value `22061789`** `[44:26]`.
- Nicole later checked prod. **Assignment 89 doesn't exist in group 17**: it isn't in Change Access (which jumps from 47 to 91), the employee view or the inventory view `[1:23:00–1:24:35]`. So `22061789` is a test-only number with no data behind it.
- **Likely causes (our analysis, not confirmed):** (a) the test number has no data, and/or (b) the views filter on the 8-digit value at level 7, while per Nicole an AGM should get group-wide GM scope (`220617`).
- Locally, the module view returned **132 rows** `[1:23:57]`. Nicole counted rows in prod and Santosh thanked her for confirming the count; the transcript doesn't give her number. She also saw records for **assignment 91** in the prod module view and asked whether 91 is "the fake profile that's being used, even though it says 89". That's unresolved, and Santosh will check with Ranjitha `[1:25:56]`.

### 2.3 Issue 3: position type data (OPEN)

- Santosh's query showed the AGM record with **position type B**. He expected **L** `[33:37–33:57]`.
- B also appears on a disbanded record. Santosh reads B as "disbanded or blocked" `[34:23, 35:29]`.
- The DB holds several position types (N, Y, T, L, B), so it isn't limited to L for acting managers `[34:44–35:11]`.
- One acting manager has type **F** with position type **L**. Another has type **R** with position type **N or Y**. Ranjitha asked what the position types mean, and nobody knew `[36:03–36:11]`.
- Santosh suspected the **SEID** in the query was wrong for the test user `[36:29]`.
- Ranjitha changed the test record's position type (to N or M; *unclear*) `[37:39]`.
- With B, the user could still become a group manager. Both agreed that's wrong: "If it is a B, then it shouldn't allow me to do anything" `[39:42–40:10]`.
- **Ranjitha's unanswered question:** an RO on a normal assignment is 8 and the same RO temporarily profiled as AGM is 7. Long-term showing as L looked correct. So what position type should a *temporary* AGM have? `[40:22–40:57]`

### 2.4 The business question we took to Nicole

> "If the person is an acting manager, should he have the rights of a group manager or an employee?" `[11:37]`

Nicole's answer: **a group manager**, for that group only (see 4.2).

---

## 3. Background we gave Nicole `[48:45–53:16]`

1. Santosh shared his screen and apologized for the impromptu call.
2. **Scope:** we're working on AGM. "The ask here is when a staff user uses this Change Role to put someone into an AGM assignment."
3. **Starting point for the demo:** logged in as Ranjitha's test user with the **National Analyst** role.
4. **Change Role path shown:** Employee, then Acting Manager, then "CF" *(unclear; possibly Field Collection)*, then `22061789`.
5. We told her we had found a **database anomaly** (the ELEVEL overwrite) and fixed it, and that the user now shows as AGM with **ELEVEL 7**. Ranjitha confirmed.
6. **Where we asked for help:** the views. Ranjitha asked, "What should this AGM be able to see?" We started on Change Access, then asked what the AGM sees *without* selecting a person (case view).
7. **Ranjitha's follow-up questions** (answered in Section 4):
   - Is "National Analyst changes role to AGM" a real-life use case?
   - If an RO gets an AGM profile in ICS, will it show in the Change Role dropdown?
   - Which number shows as the value: the real assignment or a group-level `...00` number?
   - Should it work as ELEVEL 6 for that group?
   - Does a long-term acting manager get the same rights?
   - Can someone be only an AGM, with no other role?
   - Can an RO act as manager for their own group?
8. **Santosh's closing question:** does `22061789` have any data in the prod views?

**Not raised with Nicole (still needs an SME answer):** the position type B/L question and the 7-to-6 overwrite on the Group path.

---

## 4. What Nicole told us

### 4.1 Why this is hard to test `[49:12, 55:03, ~57:30]`
- Even for training, they have to get a screenshot from a real acting group manager. From any other profile you can't see what an AGM sees.
- **Anyone profiled as acting manager would never also hold National Analyst.** Analysts have higher rights and can drop to any level, so testing as an analyst hides the real behavior.
- **Final testing must be done by a real Revenue Officer who is profiled as acting manager.**

### 4.2 What an AGM can see and do `[52:12–54:17, 1:04:57–1:05:07, 1:07:36, 1:18:38]`
- **Change Access:** only the people in the group they're authorized to act for. "That looks right."
- They **can drill into any assignment number in that group** and see its data at RO level.
- **Without selecting anyone, they see everything a Group Manager (ELEVEL 6) sees, for that group only** (e.g. `220617`). "It's as if they're pretending to be the manager... like a copy of the manager."
- **What she named:** case information, module information, employee time/activity, **Case Assignment**, **End of Month actions** and **weekly time verification**. Her ICS screenshot added: log in as the manager, change parameter information, change employee information, assign cases and view time information.
- She confirmed that an RO with an acting manager profile for another group should "literally work as E level six" for that group `[1:04:57–1:05:04]`.
- **Every "manager" title** (acting manager, long-term acting manager, acting group manager) gets full manager rights. "Focus on the word manager." Her analogy: the babysitter for the day can do everything the parent can.
- **Long-term vs regular acting:** the access is the same. The only difference is **time extracts**: a long-term acting manager in another group shouldn't have their time counted in both groups.

### 4.3 The one restriction: Case Assignment hides yourself `[1:09:25, 1:21:18]`
- When you're in as manager or acting manager, **you don't see yourself in Case Assignment**. You can't assign cases to yourself (checks and balances).
- A real manager has no cases, so they never see themselves there either.
- **Everything else is visible**, including your own cases in the case and module info, because you're seeing the whole group.
- She believes Legacy blocks this in code, specifically in Case Assignment, but she can't point to where.

### 4.4 Who can become an AGM, and how `[55:03, 1:02:47–1:03:42, 1:06:18, 1:14:55–1:16:02, 1:18:38–1:20:20]`
- **Path 1, an RO acting for their own group:** they keep the same assignment number (e.g. RO 11 = `22061711`), and the manager changes their **title/profile in ICS** to Acting Manager. They're still an RO with their own cases, and they also have authority to log in as the manager.
- **Path 2, an RO acting for a different group:** they request an **assignment number in that group from ICS** (not Entity), and ICS profiles it as acting group manager. ICS picks any free number; she thinks the range is roughly **03 to 89**, and it's never one someone already has.
- **Path 3, the Group Manager of one group** (e.g. `22061701`) covering another group: same as Path 2. They get an AGM number/profile in the other group and log in there as AGM.
- **AGM-only is possible** in a group that isn't theirs. Example: group 16 needs coverage for 3 months (long-term acting). The person requests an ICS number in group 16, and the profile says acting manager or long-term acting manager. There's a longer list of profiles, and she said she'd look it up.
- **A title change in ICS takes one day to extract into Entity.** From the next day, the person is profiled as AGM in Entity.
- In a group where someone is only acting, they have no casework. "You wouldn't have cases in two different groups."

### 4.5 One assignment number per group `[1:01:52, 1:12:15–1:14:11]`
- **A person only ever has one assignment number per group.** The profile on that number controls what they see.
- Our test data, with two numbers in group 17 for the same person, doesn't happen in real life.
- **The test approach she endorsed:** in group 17, flip that one number's profile between Acting Manager and Revenue Officer and compare the results. Also test AGM in a different group plus RO in the home group. But keep in mind that **acting in your own group (where you have cases) looks different from acting in another group (no cases).**

### 4.6 What Change Role should show `[54:40, 58:27–1:01:51, 1:03:42–1:04:48, 1:07:36–1:09:25]`
- A real AGM **wouldn't see National Analyst**. "They would see two choices here... acting manager, revenue officer."
- When we picked **Employee** as the org level for the AGM: "That's not quite right. It should have been acting manager."
- When an RO gets an AGM profile from ICS, it should appear in the dropdown: "Yes, that's what I believe we wanted."
- The value shown is **the real assignment number** (e.g. `220616xx`), not a group-level number like `22061600`.
- **Switching back:** they would change role back to their own RO self, with the rest handled in Change Access. She revised this mid-answer ("I take it back"), so **treat it as tentative**.
- **Change Access when an AGM clicks on themselves:** she isn't sure. She needs screenshots from a real AGM.

### 4.7 Analysts and entity staff: Legacy vs modern `[58:27–1:01:51]`
- **In Legacy,** to see manager-only screens an analyst logs out completely, goes back through login, selects an access level, types the group number and then "pretends" to be the GM.
- **The goal for modernized Entity** is to make it easier for **entity staff only** (not regular analysts) to go in and out of Case Assignment.
- **It's undecided** whether that belongs in Change Role or Change Access ("we never landed on" it). She suggested bringing in **Sarah and Eric**.
- "Access is probably the most complicated thing of all of this because it determines everything else."

### 4.8 Prod data check for `22061789` `[1:22:50–1:25:56]`
- Assignment 89 doesn't exist in group 17 in prod: it's not in the employee view, inventory or Change Access (which jumps from 47 to 91). She asked, "That's what you want, right?" and Santosh said "Correct."
- She sees records for **91** in the module view and asked whether that's the fake profile. **This is OPEN.**

### 4.9 Follow-ups Nicole offered
- **Screenshots** from a real RO with an AGM profile, in ICS and Entity ("five screenshots or something").
- The full **list of ICS profiles**.
- **Screen-share validation** of our changes.

---

## 5. Business rules distilled

| # | Rule | Confidence | Source |
|---|---|---|---|
| **R1** | An AGM (ELEVEL 7) gets **Group Manager (ELEVEL 6) rights, scoped to the group of the AGM assignment** (its first 6 digits). | Confirmed | `[53:16]`, `[1:04:57]` |
| **R2** | Every manager-type title (Acting Manager, Long-Term Acting Manager, Acting Group Manager) gets R1. | Confirmed; the full title list is pending (Q2) | `[1:07:36]` |
| **R3** | An AGM sees **nothing outside that group**. | Confirmed | `[52:12]`, `[1:05:07]` |
| **R4** | For an AGM, Change Access lists **only people in that group**, and the AGM can drill into any of them at RO level. | Confirmed | `[52:12–53:03]` |
| **R5** | In Case Assignment, **the logged-in manager or AGM never appears** as an assignable employee. | Rule confirmed; the Legacy code isn't located (Q6) | `[1:09:25]`, `[1:21:18]` |
| **R6** | **One assignment number per person per group.** The profile on it controls access. | Confirmed | `[1:01:52]` |
| **R7** | Change Role lists **only the user's own profiles** (e.g. Acting Manager, Revenue Officer), with the **real assignment number** as the value. No National for regular users. | Likely ("I believe"); confirm | `[1:03:42–1:04:48]` |
| **R8** | ELEVEL comes from the **selected assignment's profile**, not from the org level the user picked. **Switching roles never changes stored ELEVEL.** | Our design decision, consistent with Nicole | `[27:50]`, `[54:40]` |
| **R9** | Profile changes arrive from ICS through the **daily extract** and take effect in Entity the next day. | Confirmed | `[1:19:40]` |
| **R10** | Long-term acting differs **only in time extracts** (no double-counted time), not in access. | Confirmed | `[1:07:36]` |
| **R11** | An assignment with position type **B** (disbanded/blocked) grants **no access**. | **OPEN**; this is our assumption (Q1) | `[40:05]` |
| **R12** | The RO profile (ELEVEL 8) sees **only the RO's own assignment and cases**, with no manager functions. | Confirmed | `[1:05:07]` |
| **R13** | Real AGMs never hold National Analyst. In Legacy, analysts can drop to any level but must be **in as a manager** to see manager-only screens. | Confirmed for Legacy; modern entity-staff behavior is **OPEN** (Q3) | `[55:03]`, `[58:27]` |

---

## 6. Implications for the code (our analysis, not Nicole's words)

1. **View scoping.** If the views filter on `(level = 7, value = 22061789)`, an AGM gets nothing. The session should translate **ELEVEL 7 into effective level 6 with value = first 6 digits of the assignment**. Keep 7 for display, audit and the Case Assignment self-exclusion.
2. **Change Role writes.** Remove the dropdown-to-ELEVEL mapping from anything that persists. Change Role should set **session context only**, with no UPDATE on role or assignment rows.
3. **Change Role options.** For non-analysts, build the options from the user's own assignments (from the ICS extract), not from a free-form Org/Level/value entry. The analyst and entity-staff flow is undecided (Q3).
4. **Case Assignment.** Exclude the session user's own assignment(s) when the effective level is GM (that is, ELEVEL 6 or 7).
5. **Position type.** Don't hard-code "L = acting" or "B = blocked" until Q1 is answered.
6. **Test data.** Retire the test user that has National, RO and AGM in the same group. Use realistic personas (Section 10.1) with assignment numbers that have data behind them.

---

## 7. Open questions

| # | Question | Who to ask |
|---|---|---|
| **Q1** | What do the position type codes (N, Y, T, L, B, M?) and the type column (F vs R) mean? Which applies to a temporary AGM vs a long-term one? Does B mean disbanded/blocked, and therefore no access? | Nicole / Eric / Brian Russell |
| **Q2** | What's the full list of ICS profile titles that count as "manager"? | Nicole (offered) |
| **Q3** | Should the entity-staff shortcut into Case Assignment live in Change Role or Change Access? Is it for entity staff only? *Dec 2: for acting managers, switching roles is in the top menu and Change Access is for drilling down. The entity-staff question is still open.* | Sarah + Eric (Nicole's suggestion) |
| **Q4** | ~~Exactly how does an AGM switch back to their RO self?~~ **Answered Dec 2:** through the top-menu role switcher, choosing between level 8 (RO) and 6 (group) on the same ROID. | Done |
| **Q5** | What happens in Change Access when a same-group AGM clicks their own row? | Nicole (screenshots) |
| **Q6** | Where in Legacy is the Case Assignment self-exclusion implemented? | Dev team (search the Legacy code) |
| **Q7** | What range of assignment suffixes does ICS issue (03 to 89?), and does Entity need to validate it? | Nicole / ICS |
| **Q8** | Prod module view shows records for `22061791`. What is 91, and does the local count of 132 rows match prod? | Ranjitha (Santosh to follow up) |
| **Q9** | Does the fix also stop the 7-to-6 overwrite on the Group path? | Re-test (TC-02) |
| **Q10** | Are time extracts for long-term acting managers in scope for this story? | PO / Eric |

---

## 8. Action items

| Owner | Action |
|---|---|
| Santosh | Finish the Change Role fix and the view scoping, then screen-share with Nicole to validate. |
| Santosh + Ranjitha | Build the "mind map" of how AGM should work. The diagrams below are a starting point. |
| Ranjitha | Rebuild the test data: no National on the AGM persona, one number per group, RO in one group plus AGM in another, and a same-group AGM via a profile change. |
| Ranjitha | Answer the 91-vs-89 question (Q8). |
| Nicole | Send screenshots from a real RO with an AGM profile, plus the ICS profile list. |
| Team | Bring Eric and Sarah in on entity-staff access (Q3), and optionally Brian Russell. |
| Business | Final UAT by a real RO profiled as AGM. |

---

## 9. Diagrams

### D1. How someone becomes an AGM (ICS to Entity)

```mermaid
flowchart TD
    S(["A group needs acting manager coverage"]) --> Q{"Does the person already have<br/>a number in that group?"}
    Q -->|"Yes: an RO in that group"| P1["Manager changes that RO's title in ICS<br/>to Acting Manager<br/>Same assignment number, e.g. 22061711"]
    Q -->|"No: an RO or a GM from another group,<br/>including long-term cover"| P2["Person requests an assignment number<br/>in the target group from ICS<br/>ICS assigns a free suffix, about 03 to 89"]
    P2 --> P3["ICS profiles the new number as<br/>Acting Manager or Long-Term Acting Manager"]
    P1 --> X["Daily ICS to Entity extract<br/>Visible in Entity the next day"]
    P3 --> X
    X --> E["Entity: the assignment carries the AGM profile<br/>Stored ELEVEL = 7"]
    E --> C["Change Role lists the user's own profiles only<br/>e.g. Acting Manager and Revenue Officer<br/>No National"]
    C --> A["Selecting Acting Manager gives<br/>Group Manager rights for that group only"]
```

### D2. Change Role: Bug 1 before and after the fix

```mermaid
sequenceDiagram
    actor T as Tester
    participant UI as Change Role screen
    participant SVC as Change Role service
    participant DB as Role and assignment tables
    participant V as Views

    Note over T,DB: BEFORE FIX
    T->>UI: Org = Employee, Profile = Acting Manager, Value = 22061789
    UI->>SVC: changeRole with level Employee, value 22061789
    SVC->>SVC: ELEVEL taken from dropdown, Employee = 8, Group = 6
    SVC->>DB: UPDATE AGM record ELEVEL from 7 to 8
    Note over DB: Overwrite persists even after switching to National
    T->>UI: Org = Group, Value = 220617
    SVC->>DB: UPDATE AGM record ELEVEL to 6

    Note over T,V: AFTER FIX, verified locally at 43m13s
    T->>UI: Org = Employee, Profile = Acting Manager, Value = 22061789
    UI->>SVC: changeRole
    SVC->>DB: READ ELEVEL of the selected assignment
    DB-->>SVC: 7
    SVC-->>UI: Session level 7, value 22061789, no DB write
    UI->>V: Query views with level 7 and value 22061789
    V-->>T: Nothing shows, OPEN Issue 2
```

### D3. Target access resolution (how it should work)

```mermaid
flowchart TD
    A["User picks a profile in Change Role"] --> B["Read profile, ELEVEL and position type<br/>from the SELECTED assignment record<br/>Never from the Org-level dropdown<br/>Never write ELEVEL back"]
    B --> PT{"Position type B?<br/>disbanded or blocked"}
    PT -->|"Yes, proposed rule, confirm Q1"| NO["No access"]
    PT -->|"No"| L{"Stored ELEVEL"}
    L -->|"0 National"| N["Analyst scope: can drill to any level<br/>Manager-only screens need a manager role<br/>Entity-staff shortcut is OPEN, Q3"]
    L -->|"6 Group Manager"| G["GM scope for own group<br/>Baseline: the AGM gets exactly this"]
    L -->|"7 Acting or Long-Term Acting Manager"| AG["Effective scope = GM, ELEVEL 6 rules<br/>Group = first 6 digits of the assignment<br/>22061789 becomes 220617"]
    L -->|"8 Revenue Officer"| R["RO scope: own assignment and own cases only<br/>No manager screens"]
    AG --> S1 & S2 & S3 & S4 & S5
    S1["Group-wide views<br/>case, module, employee and time, inventory"]
    S2["Manager actions<br/>Case Assignment, End of Month,<br/>weekly time verification,<br/>parameter and employee info"]
    S3["Change Access lists only that group's people<br/>Drill into any of them at RO level"]
    S4["Case Assignment hides the user's own assignment<br/>No self-assignment"]
    S5["Nothing outside that group"]
```

### D4. Role switching for a cross-group AGM (e.g. an RO in group 17 acting in group 16)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> RO_Home : Login
    RO_Home : RO in home group 220617xx, ELEVEL 8
    AGM_Other : Acting Manager in group 220616yy, ELEVEL 7, GM scope
    RO_Home --> AGM_Other : Change Role to Acting Manager
    AGM_Other --> RO_Home : Change Role back to Revenue Officer
    note right of AGM_Other
        Stored ELEVEL never changes on any switch
        Case Assignment hides own assignment
        Only group 220616 data is visible
    end note
```

---

## 10. Test cases

### 10.1 Test data personas
Nicole's guidance: no National on AGM personas, one assignment number per person per group, and numbers that have real data behind them. **`22061789` has no data in prod.** The numbers below are examples; swap in real ones.

| Persona | Assignments | Profile and expected stored ELEVEL |
|---|---|---|
| **P1** RO only | `22061711` | Revenue Officer, 8 |
| **P2** Same-group AGM (P1 after an ICS title change) | `22061711` (same number) | Acting Manager, 7 |
| **P3** Cross-group AGM | `220617xx` + `220616yy` | RO, 8 (group 17); Acting Manager, 7 (group 16) |
| **P4** GM covering another group | `22061701` + `220616zz` | Group Manager, 6 (group 17); Acting Manager, 7 (group 16) |
| **P5** AGM only, long-term | `220616ww` only | Long-Term Acting Manager, 7 |
| **P6** Blocked | An AGM assignment with position type B | Expected: no access (Q1) |
| **P7** Control GM | `22061701` | Group Manager, 6 (baseline for parity checks) |
| **P8** Control analyst | National | 0 |

### 10.2 ELEVEL integrity (regression for Bug 1)

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-01 | Original test user (National + AGM `22061789`) | Change Role: Org = Employee, Acting Manager, `22061789`. Query the DB. | The AGM record's ELEVEL stays **7** | R8 | **Passed locally after the fix** `[43:13]` |
| TC-02 | Same user | Change Role: Org = Group, `220617`. Query the DB. | It stays **7** (before the fix it became 6) | R8 | Not re-tested (Q9) |
| TC-03 | P3 | Round trip RO, AGM, RO, AGM. Query the DB after each switch. | Stored ELEVELs never change (8 and 7) | R8 | Not run |
| TC-04 | P3 | After the switches, restart the service and refresh the UI | Stored and session values are unchanged | R8 | Not run |
| TC-05 | P3 | Switch to AGM. Inspect the request/log parameters sent to the views. | Effective scope is GM for group `220616`; the display level is 7 | R1 | Not run |
| TC-06 | Any | Trace the SQL during Change Role | **No UPDATE/INSERT** on role or assignment tables | R8 | Not run |

### 10.3 Change Role options

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-07 | P3 | Open Change Role | Shows exactly: Revenue Officer (`220617xx`) and Acting Manager (`220616yy`). **No National.** | R7 | Not run |
| TC-08 | P3 | Look at the AGM option's value | The real assignment number, **not** a group-level `...00` number | R7 | Not run |
| TC-09 | P2 | Open Change Role, switch to Acting Manager, then switch back to RO | AGM is offered; switching back to RO works | R7 | Unblocked Dec 2; see S-01 to S-05 in the same-group prompt |
| TC-10 | P1 | Open Change Role | No Acting Manager option | R7 | Not run |
| TC-11 | P1 | Simulate the ICS title change to Acting Manager plus the daily extract. Log in. Then revert the title and extract again. | AGM appears with stored ELEVEL 7; after the revert it disappears and ELEVEL is back to 8 | R9 | Not run |

### 10.4 AGM gets GM scope for the group (parity: compare each result against P7 for the same group)

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-12 | P2 | As AGM, open the case view (no person selected) | All of group 17's cases; **row count = GM's** | R1 | Not run |
| TC-13 | P2 | Open the module view | Group-wide; matches the GM | R1 | Not run |
| TC-14 | P2 | Open the employee time/activity view | Group-wide; matches the GM | R1 | Not run |
| TC-15 | P2 | Open the inventory view | Group-wide; matches the GM | R1 | Not run |
| TC-16 | P2 | Open Case Assignment | Accessible; lists the group's ROs **except the AGM themselves** | R1, R5 | Not run |
| TC-17 | P2 | Open End of Month actions and run one | Accessible and works | R1 | Not run |
| TC-18 | P2 | Open weekly time verification | Accessible | R1 | Not run |
| TC-19 | P2 | Edit parameter info and employee info | Allowed (per Nicole's ICS screenshot) | R1 | Not run |
| TC-20 | P2 | Open Change Access | Lists **only** group 17's people | R4 | Not run |
| TC-21 | P2 | In Change Access, select another RO's assignment | RO-level view of that RO's data | R4 | Not run |

### 10.5 Boundaries (negative tests)

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-22 | P3 | As AGM in group 16, try every view and filter, plus direct URLs/API calls for group 17 and others | **Only group 16 data** | R3 | Not run |
| TC-23 | P3 | Switch back to RO (`220617xx`) | Only their own cases; no manager screens | R12 | Not run |
| TC-24 | P1 | Navigate directly by URL/API to Case Assignment, End of Month and time verification | Denied | R12 | Not run |
| TC-25 | P6 | Log in, open Change Role and try to switch into the AGM/GM role | **No access**; cannot become a manager | R11 | Blocked on Q1 |
| TC-26 | P2 | Try analyst-level (above group) functions | Denied | R3 | Not run |

### 10.6 Same-group vs cross-group vs other AGM types

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-27 | P2 | As AGM in their own group, open case and module info, then Case Assignment | Sees all of group 17, **including their own cases**; Case Assignment hides self | R1, R5 | Not run |
| TC-28 | P3 | As AGM in group 16, open the case views and Case Assignment | No own casework in group 16; Case Assignment lists group 16's ROs | R1 | Not run |
| TC-29 | P4 | Switch to AGM (group 16), then back to GM (group 17) | GM scope in group 16 only, then GM scope in group 17 only; no bleed-over | R1, R3 | Not run |
| TC-30 | P5 | Repeat TC-12 to TC-21 against group 16 | Identical to a regular AGM | R2, R10 | Not run |
| TC-31 | P5 | Log in | User can get in and use the AGM profile with no other role | R2 | Not run |

### 10.7 Analysts and UAT

| ID | Persona | Steps | Expected | Rule | Status |
|---|---|---|---|---|---|
| TC-32 | P8 | Drill to group level; try Case Assignment without changing role into a manager | Legacy: manager screens need a manager role. Modern entity-staff shortcut: TBD | R13 | Blocked on Q3 |
| TC-33 | A real RO profiled as AGM | Run TC-12 to TC-22 in the test environment and compare with Nicole's screenshots | Matches Legacy behavior | All | Needs the business user |
