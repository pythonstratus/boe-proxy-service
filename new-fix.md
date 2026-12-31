Found the bug on lines 745–747 of `PriorityPage.tsx`. The `tinFileSource` branch calls **`formatToTinFileSource`**, a different function from the `formatLabelTinFileSource` we looked at. The API already sends the label (`"IMF"`), and `formatToTinFileSource` evidently doesn't recognize it, so it returns blank.

Change line 747 from:

```tsx
return rowData[col.field] !== null ? formatToTinFileSource(rowData[col.field].toString()) : "";
```

to:

```tsx
return fmtTinFileSource(rowData[col.field]);
```

and add the import at the top of the file:

```tsx
import { fmtTinFileSource } from "@/utils/caseAssignmentCsv";
```

`fmtTinFileSource` maps codes like `"1"` to IMF, passes labels like `"IMF"` through unchanged, and blanks null, empty and `0`. So the screen will now match the CSV. If `formatToTinFileSource` is no longer used anywhere in the file, remove it from the `tableUtils` import too so lint doesn't complain.

Next, reload `/case-assignment/group-summary/auto-select`, and TIN File Source should show IMF. Also run a search across all files for `formatToTinFileSource`. Any other screen that uses it will have the same blank column, and you can apply the same one-line change there.


### fix

Yes, start the new branch from an up-to-date `dev`. Your uncommitted edits can come along by stashing them first. Run these in PowerShell from `entity-ui`:

**1. See what changed and where you are**
```powershell
git status
git branch --show-current
```
You should see `PriorityPage.tsx` modified. Maybe also `caseAssignmentCsv.ts` and the million-dollar page if you left the debug block in, so remove that block first.

**2. Set the edits aside, update dev, create the branch**
```powershell
git stash push -m "EN-1861 tin file source"
git checkout dev
git pull origin dev
git checkout -b EN-1861-tin-file-source
git stash pop
```
If `stash pop` reports a conflict (only likely if dev changed the same lines), stop and send me the output.

**3. Stage only the ticket files**
```powershell
git add src/app/components/GroupSummaryPriorityPage/PriorityPage.tsx
git add src/utils/caseAssignmentCsv.ts
git status
```
Add any other file where you replaced `formatToTinFileSource` too. Under "Changes to be committed", check that nothing unrelated is listed, such as `.env` files or `.next/`.

**4. Commit and push**
```powershell
git commit -m "EN-1861: Show TIN File Source on Group Summary Auto Select" -m "PriorityPage used formatToTinFileSource, which blanked label values like IMF returned by the API. Use shared fmtTinFileSource so screen and CSV match."
git push -u origin EN-1861-tin-file-source
```

Then open a PR from `EN-1861-tin-file-source` into `dev`. The push output prints the link. If the earlier `EN-1861-case-assignment-csv` PR hasn't merged yet, you could instead push this commit onto that branch, so the ticket ends up in one PR. Tell me if you'd prefer that and I'll give you those commands.
