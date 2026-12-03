# Change Role Pop-up: Design Brief for Dual-Role Users (RO + Acting Manager in the Same Group)

**Source:** "Dual Role Configuration" call, Dec 3, 2026 (Minutes AI transcript). Timestamps like `[07:00]` point into it.
**Participants:** Santosh (developer, Speaker A) and Ranjitha (developer/tester, Speaker B). Nicole wasn't on this call.
**Referenced:** Nicole (Dec 2 call and her screenshots), Eric (supplied real example records), Brian Russell (forwarded the same ticket).
**Builds on:** `AGM_ELevel7_Handoff.md` (Dec 1) and `AGM_SameGroup_RoleSwitch_Prompt.md` (Dec 2). This brief covers the **UI** for the same-group switch described in the Dec 2 prompt.
**Note:** This was an auto-transcript. Garbled numbers and terms are flagged *(unclear)*.

---

## 0. Prompt for Claude Code (paste with this file and the screenshots)

```text
I need help designing and then building the Change Role pop-up for users who hold two roles on
ONE assignment: Revenue Officer and Acting Manager in the same group. This file has the requirements,
three design options with wireframes, my recommended design, a behavior spec and test cases. Background
is in @docs/agm/AGM_SameGroup_RoleSwitch_Prompt.md (Dec 2, the back-end task) and
@docs/agm/AGM_ELevel7_Handoff.md (Dec 1, business rules).

Screenshots are attached or in docs/agm/screenshots/. Section 9 says what each one shows.

How to work:
1. Read this file, the two background files and the screenshots before opening code.
2. Find the current Change Role pop-up component, its data source and its submit handler. Tell me:
   - which framework and component library it uses
   - which fields it has today
   - how the assignment dropdown is populated
   - what the submit sends to the server.
3. Using our existing components and styles, mock up Option B (recommended) and Option C from
   Section 4: static, using sample data from Section 7. Show me screenshots or a Storybook story if we
   have Storybook. Don't build Option A unless I ask.
4. Recommend one, flag anything in Section 8 (open questions) that blocks it, and wait for my OK.
5. After my OK, implement it end to end (UI + API + server-side validation) and run the test cases in
   Section 7.

Rules:
- Don't decide the open questions in Section 8. Bring them back to me.
- Switching roles must never write to the employee record or insert rows. It's session only.
- Don't change behavior for other titles (territory manager, IQA, secretary). They're out of scope.
```

---

## 1. Summary of the Dec 3 discussion

### 1.1 Ranjitha's test account, set up to look like Legacy `[00:21–01:20]`
- **National Analyst:** she set it to **-2** so her account behaves like a real RO without National. "I don't have national analyst." *What -2 means in the data isn't stated. Confirm it means "inactive" and make sure the code doesn't treat it as a real level.*
- **Group 16:** employee type RO, **title Acting Manager**, ELEVEL 7. This is the "dual role".
- **Group 15** (number transcribed as `2206155…`, *unclear*): also employee type RO, **title Acting Manager**, ELEVEL 7.
- **Group 17:** plain RO, "no other duties".
- She described this as **"how they have it in Legacy for a person with a dual role."**
- *Caveat:* Nicole said on Dec 1 that a real person wouldn't have casework in two groups. Dual roles in groups 15 **and** 16 is fine as test data, but it isn't a realistic persona.

The table Santosh asked about ("you updated the **interim**", `[00:08]`) is almost certainly **ENTEMP**. The Dec 2 transcript had it as "1N term" and "entire". Confirm.

### 1.2 Same ticket as Brian Russell's `[01:20–02:00]`
Santosh checked that this is the same ticket Brian Russell raised (Brian asked, and it was forwarded). Ranjitha confirmed and noted they had spoken to Nicole the day before.

### 1.3 The problem, shown live `[02:06–03:01]`
- Ranjitha was logged in as **Acting Manager for group 15**.
- "If I want to become an RO for the same group, how do I do that? Because there is only going to be one row in the database for this person."
- "If I want to be an RO of a **different** group, I can pick it from this box" (the assignment dropdown in Change Role). "But I want to be an RO for the **same** group."

### 1.4 UI ideas raised `[02:38, 03:08, 05:20]`
- **Santosh's first idea:** "We probably need a **checkbox** here, specifically for acting manager to take the role of an RO." If the selected assignment is an acting manager, show a checkbox like "Do you want to act as an RO?"
- **Santosh's follow-up question to Ranjitha:** once they tick it, should they pick from the dropdown and **add** the role, or should it **switch** them to RO?
- **Ranjitha's answer** `[05:56]`: **switch.** "When I'm a long-time RO and just an acting manager temporarily, I should be able to **switch between those two roles**."
- **Ranjitha's framing of the choice** `[07:00]`: "Here we need to say, **do you want to be 6 or 8**?" (transcribed as "116 or 11", *unclear*, but she repeats "group six or eight" at `[09:02]` and `[10:31]`).

### 1.5 The detection rule they agreed `[07:00–09:08]`
> "If the table has this combination of **type = R and title = Acting Manager**, then we need to give them an option to either be an **RO with E level 8** or an **acting manager**. In Legacy that is how they do it."

Santosh: "Correct." Type code **R** = Revenue Officer. This matches the Dec 1 data, where one acting manager record had "type R".

### 1.6 The ICS screen isn't the model for our UI `[04:25–05:20]`
- Ranjitha showed the ICS screen where a title change is made. When ICS updates the record, the change arrives in Entity after the next run. The RO then has **title Acting Manager**, but their **type is still Revenue Officer**.
- Santosh: "In the next screen it truly doesn't capture what we want to do... this tool doesn't actually help. Go back to our modern system."
- **Legacy's level choice (Nicole's screenshot) is the model; ICS is not.** Santosh pointed at Nicole's screen showing "Revenue Officer and Acting Manager". Ranjitha: "They have two options, to either go at group level or at RO level" `[04:00–04:16]`.

### 1.7 Change Access at RO level `[06:28–06:38]`
Ranjitha: "Doesn't need to see Change Access." Santosh: "Right." **At RO level (8), Change Access is hidden.** This matches the Dec 2 rule that Change Access exists only at group level.

### 1.8 Example records
| Record | What they found | Use |
|---|---|---|
| `27153423`, Nicole's Legacy example (transcribed "271-533-4423", *unclear*) | Type **Revenue Officer**, title **Acting Manager**, position type **B**; shows as disbanded/"dismantled". Ranjitha: "ideally... he should be given an option to either go at group level six or as eight." | The dual-role pattern. **Conflicts with the Dec 1 assumption that B = no access** (see Q3). |
| `25011105`, from Eric (transcribed "25011 I05", *unclear*) | "Oh, it changed yesterday. This guy **was** acting manager." His title has been reverted. | Shows that **titles change daily**. Tests can't rely on real records staying put, and the UI must handle a role that disappears (Section 5.7). |
| `25011548`, from Eric (the "Delgado" record) | "A **perfect example** of this guy being a revenue officer and also an acting manager." | **Best real-world example** of a dual role. Use it for UAT. |

### 1.9 Next steps agreed `[10:52–11:12]`
- **Santosh:** "Let me try one option and I'll send you a screenshot, and let's see if that actually works."
- **Ranjitha:** keep testing with her account.
- **Decided:** a dual-role user must be able to **switch** between level 6 and level 8 on the same assignment from Change Role.
- **Not yet decided:** the control itself (checkbox, radio buttons or dropdown entries). That's what this brief is for.

---

## 2. Requirements for the pop-up

| # | Requirement | Source |
|---|---|---|
| U1 | When the selected assignment has **employee type = R (Revenue Officer) and title = Acting Manager**, the pop-up lets the user choose **Group level (6), Acting Manager** or **RO level (8), Revenue Officer** for that same assignment. | `[07:00]`, `[09:02]`, `[10:31]`, Dec 2 B3 |
| U2 | It is a **switch**, not "add a role". The user can go back and forth as often as they like. | `[05:56]` |
| U3 | Any other assignment shows **no level choice**. It keeps today's single behavior: a plain RO goes straight to level 8. | Dec 2 B2 |
| U4 | Switching to a **different group** works exactly as today (pick the assignment from the dropdown). | `[02:53]` |
| U5 | At **RO level (8)**, Change Access is hidden; at **group level (6)**, it's visible. | `[06:28]`, Dec 2 B5/B6 |
| U6 | **Nothing is written** to ENTEMP when switching. The level lives only in the session. | Dec 1 R8, Dec 2 |
| U7 | The **server validates** the chosen level against what that record allows. The UI hiding an option isn't security. | Dec 2 |
| U8 | The **current role is always visible** (top menu label and inside the pop-up), so the user knows which hat they're wearing. | Our recommendation |
| U9 | It mirrors **Legacy's mental model**, an explicit "6 or 8" choice, because users are trained on it (Nicole's training-deck screenshot). | `[04:00]`, Dec 2 |
| U10 | Out of scope: territory manager, IQA, secretaries and other titles. **The design shouldn't block adding them later**, since they'd be more levels or more options. | Dec 2 B9 |

---

## 3. Data the pop-up needs (proposed shape; adapt to existing endpoints)

`GET /…/change-role/options` returns the user's own assignments, each with the levels it allows:

```json
{
  "current": { "roid": "220615xx", "level": 6 },
  "assignments": [
    {
      "roid": "220615xx", "group": "220615",
      "employeeType": "R", "title": "Acting Manager",
      "allowedLevels": [
        { "level": 6, "label": "Group level", "roleName": "Acting Manager",
          "description": "All cases and employees in group 220615, Case Assignment, End of Month, Weekly Time Verification, Change Access" },
        { "level": 8, "label": "RO level", "roleName": "Revenue Officer",
          "description": "Only my own cases, time and activity" }
      ]
    },
    {
      "roid": "220616xx", "group": "220616",
      "employeeType": "R", "title": "Acting Manager",
      "allowedLevels": [ { "level": 6 }, { "level": 8 } ]
    },
    {
      "roid": "220617xx", "group": "220617",
      "employeeType": "R", "title": "Revenue Officer",
      "allowedLevels": [ { "level": 8, "label": "RO level", "roleName": "Revenue Officer" } ]
    }
  ]
}
```

`POST /…/change-role` with body `{ "roid": "220615xx", "level": 8 }`:
- **Server:** load the record, call `getAllowedAccessLevels(record)` (one shared function), and **reject with 403 if the level isn't allowed**. Set the session (roid, level, group scope). **No DB write.**
- **Returns:** `{ roid, level, roleName, groupScope, displayLabel, canChangeAccess, landingRoute }`. The UI uses this to update the top label, show or hide Change Access and navigate.

Names are illustrative. Reuse existing endpoints and DTOs and extend them with `allowedLevels`. The key for a selection is **roid + level**, never the roid alone.

---

## 4. Design options

All wireframes use `220615xx`-style placeholders. Swap in the real test numbers.

### Option A: checkbox (Santosh's first idea)

```
+--------------------------------------------------------------+
| Change Role                                              [X] |
+--------------------------------------------------------------+
| Assignment                                                   |
| [ 220615xx - Group 220615 - Acting Manager             v ]   |
|                                                              |
| [ ] Act as Revenue Officer (my own cases only)               |
|                                                              |
|                               [ Cancel ]  [ Change Role ]    |
+--------------------------------------------------------------+
```

- **Pros:** smallest change.
- **Cons:**
  - A checkbox suggests an extra setting, not a choice between two roles. "Unchecked" has no visible meaning (does it mean Acting Manager?).
  - It's hard to show which role you're in now.
  - It doesn't match Legacy's "6 or 8".
  - It only works for exactly two states, so it won't extend to other titles later.
- **Verdict:** not recommended.

### Option B: access-level radio buttons ✅ recommended

```
+--------------------------------------------------------------+
| Change Role                                              [X] |
+--------------------------------------------------------------+
| You are currently: Acting Manager - 220615xx - Group level 6 |
|                                                              |
| Assignment                                                   |
| [ 220615xx - Group 220615 - Revenue Officer / Acting Mgr v ] |
|                                                              |
| Access level for this assignment                             |
|  ( ) Group level (6) - Acting Manager                        |
|      All cases and employees in group 220615, Case           |
|      Assignment, End of Month, Weekly Time Verification,     |
|      Change Access                                           |
|  (o) RO level (8) - Revenue Officer                          |
|      Only my own cases, time and activity                    |
|                                                              |
|                               [ Cancel ]  [ Change Role ]    |
+--------------------------------------------------------------+
```

When the selected assignment has only one level, the radios are replaced by read-only text:

```
| Assignment                                                   |
| [ 220617xx - Group 220617 - Revenue Officer            v ]   |
|                                                              |
| Access level: RO level (8) - Revenue Officer                 |
```

- **Pros:**
  - Same mental model as Legacy (pick the T-sign, then 6 or 8). It's literally Ranjitha's "do you want to be 6 or 8?"
  - Two clearly exclusive choices, each explaining what you get.
  - The extra control appears only when it's relevant.
  - Extends cleanly: a future title with more levels just gets more radios.
- **Cons:** one more control in the pop-up.

### Option C: one entry per role in the dropdown (fallback)

```
+--------------------------------------------------------------+
| Change Role                                              [X] |
+--------------------------------------------------------------+
| You are currently: Acting Manager - 220615xx - Group level 6 |
|                                                              |
| Role                                                         |
| [ Select a role                                        v ]   |
|   Group 220615 - Acting Manager (group level 6)  220615xx    |
|   Group 220615 - Revenue Officer (RO level 8)    220615xx    |
|   Group 220616 - Acting Manager (group level 6)  220616xx    |
|   Group 220616 - Revenue Officer (RO level 8)    220616xx    |
|   Group 220617 - Revenue Officer (RO level 8)    220617xx    |
|                                                              |
|                               [ Cancel ]  [ Change Role ]    |
+--------------------------------------------------------------+
```

- **Pros:** one control and fewest clicks. It extends today's "pick it from this box" pattern.
- **Cons:**
  - The list grows: each dual-role assignment adds a line.
  - The same ROID appears twice, which can look like a duplicate.
  - It's less like Legacy.
  - The option value must be roid + level, or the two entries collide.
- **Verdict:** a good fallback if the team wants the pop-up to stay a single dropdown.

### Optional add-on D: quick switch in the top bar (not required for this ticket)

```
Top bar:  Acting Manager - 220615xx - Group 220615   [ Group 6 | RO 8 ]   Change Role   Change Access
```

A two-segment toggle appears next to the current-role label **only** when the active assignment is a dual role. One click switches between 6 and 8 without opening the pop-up. Nicole wants switching "up top", and this is the fastest way to do it. Treat it as a follow-up if B or C feels slow in testing.

### Comparison

| | A: checkbox | **B: level radios** | C: flattened dropdown |
|---|---|---|---|
| Matches Legacy's "6 or 8" | Partly | **Yes** | Partly |
| Clear which role you'll be in | Low | **High** | High |
| Clicks to switch within a group | Open, tick, submit | Open, pick level, submit | **Open, pick, submit** |
| Extends to other titles later | Poor | **Good** | OK, but the list gets long |
| UI effort | Lowest | Low–medium | Low |
| Main risk | Ambiguous meaning | One extra control | Duplicate-looking entries, key collisions |

---

## 5. Detailed spec for Option B

### 5.1 Opening the pop-up
- It opens from **Change Role** in the top menu.
- **Header line:** "You are currently: {roleName} - {roid} - {level label}".
- **Assignment dropdown:** pre-selected to the **current** assignment.
- **Focus:** on the assignment dropdown.

### 5.2 Assignment dropdown
- It lists **only the user's own assignments**, with National/inactive records like -2 excluded (confirm with Q4).
- Each entry reads `{roid} - Group {group} - {titles}`. For dual roles, show both, e.g. "Revenue Officer / Acting Manager", so users can see which ones offer a choice.
- Sort by group, then roid. Nicole noted on Dec 2 that one screen wasn't "in number order".

### 5.3 Access level control
- **More than one allowed level:** render a **radio group** (fieldset with legend "Access level for this assignment"). Give each option a bold title and a one-line description of what the user gets.
- **Exactly one allowed level:** render **read-only text** instead (no disabled radios).
- **Default selection:**
  - *Proposed, confirm with Q1.* If the assignment is the current one, pre-select the **current level**. The Change Role button stays disabled until the user picks the other level.
  - *Proposed.* If it's a different assignment, pre-select **nothing** and make the user choose, like Legacy's explicit 6/8 choice.

### 5.4 Change Role button
- It stays **disabled** until the selection (roid + level) differs from the current one and, where radios are shown, a level is picked.
- **Tooltip while disabled:** "Pick a different assignment or access level."

### 5.5 Submit
1. Show a spinner on the button and disable it to prevent a double submit.
2. POST `{roid, level}`.
3. **On success:**
   - close the pop-up
   - update the top-menu label
   - show or hide **Change Access** using `canChangeAccess` (U5)
   - navigate to `landingRoute`: own inventory at 8, the group view at 6
   - show a toast: "You're now working as Revenue Officer (220615xx)."
4. **On 403:** keep the pop-up open and show an inline error: "That access level isn't available for this assignment. Your roles may have changed overnight. Please reopen Change Role." Then refresh the options.
5. **On other errors:** show an inline error and leave the session unchanged.

### 5.6 Closing without changing
- **Cancel**, **X** and **Esc** close the pop-up with no change.
- Focus returns to the Change Role menu item.

### 5.7 Stale roles (titles change daily; see Eric's `25011105`)
- **When the pop-up opens,** options always come fresh from the server.
- **When a session is still at level 6 after the title has reverted,** the next request **downgrades or forces a re-select**, rather than keeping group access. The server decides which; *confirm with Q5*.

### 5.8 Wording
- Use the **business term and the Legacy number together**: "Group level (6), Acting Manager" and "RO level (8), Revenue Officer". Users know the numbers from Legacy, and new users get the words.

### 5.9 Accessibility
- **Radios:** a real `<fieldset>`/`<legend>`; each description linked to its radio with `aria-describedby`; arrow keys move between radios.
- **Modal:** focus stays trapped inside while it's open, and **Enter** submits when the button is enabled.
- **Announcements:** the toast goes through `aria-live="polite"`.
- **Color and contrast:** don't use color alone to mark the current role, and keep contrast at AA.

### 5.10 Responsive layout
On narrow screens, the radio descriptions wrap under their titles and the buttons stack, with Change Role on top.

---

## 6. Flow

```mermaid
flowchart TD
    O["User clicks Change Role in the top menu"] --> M["Pop-up opens<br/>Shows current role<br/>Assignment pre-selected"]
    M --> S["User picks an assignment"]
    S --> AL["Allowed levels for that record<br/>getAllowedAccessLevels"]
    AL -->|"Type R and title Acting Manager"| TWO["Show radios<br/>Group level 6, Acting Manager<br/>RO level 8, Revenue Officer"]
    AL -->|"Any other record"| ONE["Show one level as read-only text<br/>Same as today"]
    TWO --> PICK["User picks a level"]
    PICK --> BTN["Change Role enabled<br/>if roid + level differs from current"]
    ONE --> BTN
    BTN --> POST["POST roid and level"]
    POST --> V{"Server: level allowed<br/>for this record?"}
    V -->|"No"| ERR["403, inline error<br/>Refresh options, keep pop-up open"]
    V -->|"Yes"| SESS["Set session roid, level, scope<br/>No write to ENTEMP"]
    SESS --> DONE["Close pop-up, update top label<br/>Change Access shown at 6, hidden at 8<br/>Go to landing page, show toast"]
```

---

## 7. Test cases (UI and behavior)

**Test data:** Ranjitha's account (groups 15 and 16 dual role, group 17 RO only, National set to -2). For UAT, use Eric's real example `25011548`. Real records change daily, so check each one before testing.

| ID | Setup | Steps | Expected |
|---|---|---|---|
| D3-01 | Ranjitha's account | Open Change Role | The dropdown lists the group 15, 16 and 17 assignments only. **No National.** The current role is shown in the header. |
| D3-02 | Same account | Select the group 15 assignment | Radios appear: Group level (6) and RO level (8), with descriptions |
| D3-03 | Same account | Select the group 17 assignment | **No radios.** Read-only text "RO level (8), Revenue Officer". |
| D3-04 | Current = group 15 at level 6 | Open the pop-up without changing anything | Level 6 is pre-selected; **Change Role is disabled** |
| D3-05 | Same | Pick RO level (8) and submit | The pop-up closes; the top label shows Revenue Officer for group 15; **Change Access is hidden**; views show only own cases; a toast appears |
| D3-06 | Current = group 15 at level 8 | Switch back to Group level (6) | The label updates; **Change Access is visible**; group-wide views, Case Assignment (without self), End of Month and Weekly Time Verification are available |
| D3-07 | Any | Switch group 15 (6) → group 17 (8) → group 16 (6) | Each switch works; scope matches the selected group only (regression for the cross-group case) |
| D3-08 | Any | Switch 6 → 8 → 6 → 8 on group 15, querying ENTEMP each time | The record is unchanged; **no rows are inserted** |
| D3-09 | Group 17 (RO only) | Call the POST directly with level 6 | **403.** The session is unchanged. |
| D3-10 | A record whose title reverted overnight (like `25011105`) | Open the pop-up, or keep using a stale level-6 session | Only level 8 is offered; the stale session is downgraded or forced to re-select (per Q5) |
| D3-11 | `27153423` (type R, title Acting Manager, **position type B**) | Open the pop-up as this user (if testable) | Behavior per **Q3**: either both levels or no group access |
| D3-12 | Any | Use the keyboard only: Tab, arrow keys, Enter, Esc | The whole flow works; focus is trapped in the modal and returns to the trigger on close |
| D3-13 | Any | Switch, then refresh the browser | The same role and level persist; the label matches |
| D3-14 | Any | Click Change Role twice quickly | Only one request is sent |
| D3-15 | Eric's `25011548` (UAT, real data) | Log in as that user (or impersonate, if allowed) and switch both ways | It matches Legacy's 6/8 behavior from Nicole's screenshot |

---

## 8. Open questions (don't decide these; bring them back)

| # | Question | Who |
|---|---|---|
| **Q1** | **Which control do we use:** checkbox (A), radios (B, recommended) or flattened dropdown (C)? Santosh is prototyping one option to show Ranjitha. | Santosh + Ranjitha, then Nicole to sanity-check |
| **Q2** | **What's the default level** when a dual-role user picks the assignment, or logs in? Legacy makes them choose explicitly. | Nicole |
| **Q3** | **What about position type B (disbanded) with type R and title Acting Manager**, like `27153423`? Ranjitha said "ideally" it should offer 6 or 8, but the Dec 1 assumption was that B means no access. | Nicole / Eric |
| **Q4** | **What does -2 on the National Analyst record mean?** Should those records be excluded from the dropdown? | Ranjitha |
| **Q5** | **When a title reverts overnight** and the user still has a level-6 session, do we force a re-select or silently drop to 8? | Team, then Nicole |
| **Q6** | **Exact title values:** does "Acting Manager" include Long-Term Acting Manager and Acting Group Manager for this rule? (Carried over from Dec 2, O2.) | Nicole / Eric |
| **Q7** | **Do we want the top-bar quick switch (Option D)** now or later? | Team |

---

## 9. Screenshot guide (attach with this file)

| # | Screenshot | What it shows |
|---|---|---|
| SS-A | **Our current Change Role pop-up** | The baseline: the fields and dropdown that exist today |
| SS-B | **Ranjitha's ENTEMP rows** for groups 15, 16 and 17 plus the National -2 record | The test data |
| SS-C | **The ICS title-change screen** | Context only: title becomes Acting Manager, type stays Revenue Officer. **Not a model for our UI.** |
| SS-D | **Nicole's Legacy screenshot** (the T-sign level field with 6/8 and the menu changing on the right) | **The model** for the level choice |
| SS-E | **Record `27153423`** (type RO, title Acting Manager, position B) | The Q3 example |
| SS-F | **Record `25011548`** (Eric's dual-role example) | The UAT example |
| SS-G | **Santosh's prototype screenshot**, once he sends it | Compare it against Options A, B and C |

If a screenshot doesn't match these descriptions, say so instead of assuming.
