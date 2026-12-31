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
