# Detailed Practice Notes & File Mapping

## File → Phase Mapping

### Phase 1 – Foundations
- MonthlyBudget-Template-01.xlsx → start blank
- MonthlyBudget-Formatting-01.xlsx
- MonthlyBudget-Functions-01.xlsx
- MonthlyBudget-ReferenceTypes-01.xlsx
- MonthlyBudgetCOMPLETE-01.xlsx (compare your work)
- Excel101ExtraPractice-01.xlsx
- MathematicalFormulas-01.xlsx
- OrderOfOperation-01.xlsx

### Phase 2 – Formulas & Lookups
- Excel365Functions-01.xlsx (priority)
- Customers-01.xlsx
- Excel102ExtraPractice-01.xlsx + COMPLETED-Excel102ExtraPractice-01.xlsx
- Jan2015Sales.txt through Dec2015Sales.txt (import + clean)

### Phase 3 – PivotTables
- Excel102Exercises.xlsx
- Excel-103-Advanced-ExerciseFile-01.xlsx
- Excel103ExtraPractice-01.xlsx + COMPLETED version
- ManagingAndSummarizingLargeExcelDatasets-01.pdf

### Phase 4 – Power Query
- Orders_2025-10.csv, Orders_2025-11.csv, Orders_2025-12.csv (append practice)
- SalesData-TEXT-IMPORT.txt
- CleaningUpData.xlsx
- NorthwindDB-IMPORT.zip

### Phase 5 – Dynamic Arrays
- Excel365Functions-01.xlsx
- Any cleaned table from previous phases

### Secondary / Optional
- VBA / .xlsm files (COM-*, AutomateSumFunction, etc.) — only if you need macros after mastering Power Query
- CustomersOrders-01.accdb — for Power Pivot relational practice
- EXCEL+FUNCTIONS.pptx, ExcelMacrosAndVBA-PP.pptx — reference only

## Practice Challenges (Do These)

1. **Power Query Append Challenge**
   - Import the three Orders_2025-*.csv files
   - Clean column types, remove blanks, standardize
   - Append into one table
   - Add a calculated column for Month
   - Load to Excel Table and create a Pivot

2. **Dynamic Report**
   - From the combined Orders table
   - Use `=UNIQUE` for a region list
   - Use `=FILTER` to show only high-value orders
   - Use `=SORT` on the filtered result

3. **Lookup Practice**
   - Use XLOOKUP to pull customer details into a summary sheet
   - Handle missing matches with the if_not_found argument

4. **Refresh Test**
   - After building the Power Query, edit one source CSV and refresh the query + Pivot

## After the Core Phases

- Build the [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md) to combine Power Query, dynamic arrays and DAX in one report.
- Follow the [industry upskilling roadmap](INDUSTRY-UPSKILLING-ROADMAP.md) for SQL, pandas, BI, warehouses, dbt and interview preparation.
- Use the [Power Query recipe book](POWER-QUERY-RECIPES.md), [dynamic array and LAMBDA cookbook](DYNAMIC-ARRAY-LAMBDA-COOKBOOK.md) and [DAX patterns](DAX-PATTERNS.md) for reference while building reports.

## Notes
- Always work with Excel Tables when possible.
- Prefer Power Query for any repeated cleaning.
- Document your Power Query steps (they are visible in the Applied Steps pane).
- For interviews, practice explaining your process out loud.

Update this file as you complete challenges.
