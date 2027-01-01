# Power Query Recipe Book

These recipes extend Days 16–19 of the [25-day Excel tracker](excel_tracker.md). Those days introduce importing, cleaning, append, merge, folder imports and parameters. This page collects reusable M patterns, the checks to run after each one, and the mistakes that usually break a refresh.

Each recipe shows the M you can paste into **Home > Advanced Editor**. Replace table and column names with your own. The examples use the monthly orders files already in this repo: [Orders_2025-10.csv](Orders_2025-10.csv), [Orders_2025-11.csv](Orders_2025-11.csv) and [Orders_2025-12.csv](Orders_2025-12.csv).

The logic of the recipes was checked by reproducing the same transformations in pandas on those files. Power Query itself was not run here, so confirm the step names in your Excel version.

## Before you start

- Keep raw files unchanged. Do every cleaning step in Power Query so a refresh repeats it.
- Name queries by role: `stg` for staging, `qry` for combined outputs, `chk` for checks.
- After each recipe, record the row count and a control total. A refresh that silently drops rows is worse than a refresh that fails.

## 1. Unpivot month columns

**Use when:** a report stores months across columns, such as `Jan`, `Feb`, `Mar`, and you need one row per item and month.

**Sample shape**

| Product | Jan | Feb | Mar |
| --- | --- | --- | --- |
| A | 10 | 12 | 9 |
| B | 4 |  | 7 |

```powerquery
let
    Source = Excel.CurrentWorkbook(){[Name = "MonthlyWide"]}[Content],
    Typed = Table.TransformColumnTypes(Source, {{"Product", type text}}),
    Unpivoted = Table.UnpivotOtherColumns(Typed, {"Product"}, "Month", "Amount"),
    Amounts = Table.TransformColumnTypes(Unpivoted, {{"Amount", type number}})
in
    Amounts
```

**Checks**

- The output has one row per product and month. Two products and three months give six rows, including blanks, unless you remove blank amounts.
- The sum of `Amount` after unpivoting equals the sum of the month columns before unpivoting.
- `Table.UnpivotOtherColumns` keeps the identifier columns you list. `Table.Unpivot` unpivots only the columns you name, which is safer when extra columns may appear later.

**Common mistake:** unpivoting a total column as if it were a month. Remove totals before unpivoting, or the total is counted again.

## 2. Merge with the right join kind

**Use when:** you need columns from another table, or you need to find keys that do not match.

| Join kind | Keeps | Typical use |
| --- | --- | --- |
| Left Outer | All rows from the first query, matched columns from the second | Add customer attributes to orders |
| Inner | Only matching rows | Keep orders that have a valid customer |
| Full Outer | All rows from both queries | Reconciliation |
| Left Anti | Rows from the first query with no match | Orders whose customer ID is missing from the customer list |
| Right Anti | Rows from the second query with no match | Customers with no orders |

```powerquery
let
    Orders = qryOrdersAll,
    Customers = qryCustomers,
    Merged = Table.NestedJoin(
        Orders, {"CustomerID"},
        Customers, {"CustomerID"},
        "Customer", JoinKind.LeftOuter
    ),
    Expanded = Table.ExpandTableColumn(Merged, "Customer", {"Segment"}, {"Segment"})
in
    Expanded
```

**Checks**

- A left outer merge should not change the number of order rows. If it does, the customer key is duplicated.
- Count nulls in the expanded column. Those are unmatched orders.
- Run a left anti merge and confirm its row count equals the null count from the left outer merge.

**Common mistake:** joining text IDs to numeric IDs, or IDs with trailing spaces. Trim and change both keys to the same type before merging.

## 3. Parameters for paths and dates

**Use when:** the folder location or reporting month changes, and you do not want to edit several queries.

1. Create a parameter `FolderPath` of type text, for example `C:\Reports\Orders`.
2. Create a parameter `ReportMonth` of type date.
3. Reference the parameters in queries instead of hardcoding the path.

```powerquery
let
    Source = Folder.Files(FolderPath),
    Visible = Table.SelectRows(Source, each not Text.StartsWith([Name], "~$")),
    CsvOnly = Table.SelectRows(Visible, each Text.EndsWith([Name], ".csv"))
in
    CsvOnly
```

**Checks**

- Change the parameter, refresh, and confirm the query reads the new location.
- Document the parameter values in the workbook notes so another person can refresh it.

**Common mistake:** storing a path that only exists on one computer. Prefer a parameter, and mention the expected folder layout in the README.

## 4. Combine a folder of monthly files

**Use when:** each month arrives as a new file with the same columns.

The reliable starting point is **Get Data > From File > From Folder**, then **Combine & Transform**. Use the sample file to define the transformation, and check that every file uses the same headers. The M below shows the same idea explicitly:

```powerquery
let
    Source = Folder.Files(FolderPath),
    CsvOnly = Table.SelectRows(
        Source,
        each Text.EndsWith(Text.Lower([Name]), ".csv") and not Text.StartsWith([Name], "~$")
    ),
    Imported = Table.AddColumn(
        CsvOnly,
        "Data",
        each Table.PromoteHeaders(
            Csv.Document([Content], [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
            [PromoteAllScalars = true]
        )
    ),
    Named = Table.AddColumn(Imported, "SourceFile", each [Name]),
    Selected = Table.SelectColumns(Named, {"SourceFile", "Data"}),
    Expanded = Table.ExpandTableColumn(
        Selected,
        "Data",
        Table.ColumnNames(Selected{0}[Data]),
        Table.ColumnNames(Selected{0}[Data])
    )
in
    Expanded
```

**Checks on the repo files**

| File | Rows |
| --- | ---: |
| Orders_2025-10.csv | 69 |
| Orders_2025-11.csv | 66 |
| Orders_2025-12.csv | 61 |
| Combined | 196 |

These counts match the pandas foundation exercise that stacks the same three files. If your combined query returns a different count, look for a header row imported as data, a temporary file, or a file with a different delimiter.

**Common mistake:** combining files whose headers differ by spelling or spacing. `Table.Combine` aligns columns by name, so `Order ID` and `OrderID` become separate columns.

## 5. Handle errors without hiding them

**Use when:** some values cannot be converted, and you need both a clean result and a list of problems.

```powerquery
let
    Source = qryOrdersAll,
    SafeAmount = Table.AddColumn(
        Source,
        "AmountSafe",
        each try Number.From([OrderTotal]) otherwise null
    ),
    Flagged = Table.AddColumn(
        SafeAmount,
        "AmountError",
        each [AmountSafe] = null and [OrderTotal] <> null
    ),
    Problems = Table.SelectRows(Flagged, each [AmountError] = true)
in
    Flagged
```

**Checks**

- `try ... otherwise` replaces an error with a value. Always keep a flag or a separate error query, otherwise bad rows disappear into nulls.
- Count error flags and review those rows before reporting.
- `Table.RemoveRowsWithErrors` is acceptable only when the removed rows are counted and explained.

**Common mistake:** using `otherwise 0` for failed conversions. A zero changes totals, while a null can be counted and investigated.

## 6. Append files and keep the source name

```powerquery
let
    Oct = Table.AddColumn(stgOrdersOct, "SourceFile", each "Orders_2025-10.csv"),
    Nov = Table.AddColumn(stgOrdersNov, "SourceFile", each "Orders_2025-11.csv"),
    Dec = Table.AddColumn(stgOrdersDec, "SourceFile", each "Orders_2025-12.csv"),
    Combined = Table.Combine({Oct, Nov, Dec})
in
    Combined
```

**Checks**

- Group by `SourceFile` and compare counts with the source files: 69, 66 and 61.
- Append requires matching column names. Rename columns in staging queries before appending.

## Recipe checklist

- [ ] Unpivoted data reconciles to the wide totals.
- [ ] Merge row counts are unchanged unless the join is meant to filter.
- [ ] Unmatched keys are listed with an anti join.
- [ ] Paths and reporting dates are parameters.
- [ ] Folder combine ignores temporary files and records the source file.
- [ ] Conversion errors are flagged, not replaced with zero.
- [ ] A refresh after adding a new monthly file changes the row count by the expected amount.

Related: [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md), [production workbook checklist](production_workbook_checklist.md), [dashboard build checklist](DASHBOARD-BUILD-CHECKLIST.md).
