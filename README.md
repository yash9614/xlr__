# Modern Excel Learning Path for Data Analysis

**Goal:** Master Excel skills that are actually used in industry and tested in data analyst / analyst interviews in 2025-2026. Skip outdated techniques.

**Recommended version:** Microsoft 365 (Excel 365) or Excel 2021+. Many modern functions (XLOOKUP, FILTER, UNIQUE, etc.) require this. Power Query works in Excel 2016+.

**Time estimate:** 2-4 weeks of focused practice (1-2 hours/day).

---

## 25-Day Excel Tracker

For a day-by-day plan built from the phases above, see the [Excel Tracker: 25-Day Plan](excel_tracker.md). It covers Day 1 to Day 25 with source files, specific concepts and formulas, hands-on must-dos, interview questions with answers, and a pathway to production-level Excel. It also includes extra practice with larger datasets, a FoodMart Power Pivot/DAX extension, and scenario interview prompts.

---

## More Practice and Checklists

- [Industry Upskilling Roadmap](INDUSTRY-UPSKILLING-ROADMAP.md): priorities, must-dos, a 12-week plan, portfolio projects and interview preparation for moving from data analysis into analytics engineering and data science.
- [Business Analytics Case Studies in Excel and Power BI](BUSINESS-ANALYTICS-CASE-STUDIES.md): a retail orders investigation and a healthcare KPI exercise covering Power Query, dynamic arrays, DAX, dashboard design and stakeholder write-ups.

- [Additional Practice Datasets](practice_datasets.md): larger datasets from [yash9614/dapz](https://github.com/yash9614/dapz) (FoodMart star schema, NYCCollisions, LAXFlights, PivotTable case studies), linked rather than copied, and mapped to tracker days.
- [Power Query Recipe Book](POWER-QUERY-RECIPES.md): unpivot, merge join kinds, parameters, folder combine, error handling and append checks.
- [Dynamic Array and LAMBDA Cookbook](DYNAMIC-ARRAY-LAMBDA-COOKBOOK.md): FILTER, UNIQUE, SORT, TAKE, SCAN, REDUCE, MAP, LET and named LAMBDA formulas.
- [DAX Patterns](DAX-PATTERNS.md): CALCULATE filter context, percent of total, running totals, year to date and year-over-year measures.
- [Excel Interview Q&A](EXCEL-INTERVIEW-QA.md): 16 practical questions with the answer directly below each question.
- [Dashboard Build Checklist](DASHBOARD-BUILD-CHECKLIST.md): question, data, model, layout, interaction and review checks.
- [Business Analytics Case Study Template](BUSINESS-ANALYTICS-CASE-STUDY-TEMPLATE.md): stakeholder brief, KPI tree, data dictionary, SQL and Power Query steps, dashboard wireframe, recommendations memo, and a worked orders example.
- [Production Workbook Checklist](production_workbook_checklist.md): a one-page sign-off list to tick at the end of the 25 days.
- [Scenario Interview Prompts](excel_tracker.md#scenario-interview-prompts-choosing-the-right-tool): 8 scenarios on choosing between Power Query, dynamic arrays, PivotTables and Power Pivot.
- Day 21 of the tracker has a [FoodMart Power Pivot and DAX extension](excel_tracker.md#day-21--foodmart-power-pivot-and-dax-extension) with a star schema and basic measures.

## Related Repos

- [yash9614/makan_m SQL tracker](https://github.com/yash9614/makan_m/blob/main/question_tracker.md) and [pandas tracker](https://github.com/yash9614/makan_m/blob/main/pandas_tracker): practice questions with solved industry patterns.

- [yash9614/dapz](https://github.com/yash9614/dapz): Maven course materials, including the Excel, Power Query/Power Pivot/DAX and PivotTable courses whose datasets are listed in [Additional Practice Datasets](practice_datasets.md).

## What to Skip / Deprioritize

- Heavy VBA / macros for everyday data cleaning (prefer **Power Query**)
- VLOOKUP as primary lookup (learn **XLOOKUP** first; know VLOOKUP exists for older files)
- Old array formulas (Ctrl+Shift+Enter)
- Access databases for most analyst work (unless specific role requires it)
- Manual copy-paste data cleaning

## Core Modern Skills (Priority Order)

1. **Excel Tables** + structured references
2. **Core formulas**: SUMIFS, COUNTIFS, AVERAGEIFS, IF, IFERROR, text/date functions
3. **XLOOKUP** (modern lookup)
4. **PivotTables** + PivotCharts + Slicers (still the #1 analysis tool)
5. **Power Query** (Get & Transform) — the biggest differentiator
6. **Dynamic Arrays**: FILTER, UNIQUE, SORT, SORTBY, SEQUENCE
7. **Power Pivot + basic DAX** (for multi-table models / larger data)

---

## Structured Learning Path

### Phase 1: Foundations & Clean Habits (1-2 days)
**Focus:** Tables, formatting, basic calculations, data hygiene.

**Practice files in this repo:**
- `MonthlyBudget-*.xlsx` series
- `Excel101ExtraPractice-01.xlsx` + COMPLETED version
- `MathematicalFormulas-01.xlsx`
- `OrderOfOperation-01.xlsx`

**Key actions:**
- Convert ranges to Excel Tables (Ctrl+T)
- Use structured references
- Absolute vs relative references
- Basic formatting + conditional formatting

### Phase 2: Core Formulas + Lookups (2-3 days)
**Focus:** Conditional aggregation and modern lookups.

**Practice files:**
- `Excel365Functions-01.xlsx`
- `Customers-01.xlsx`
- `Excel102ExtraPractice-01.xlsx` + COMPLETED
- Sales text files (Jan-Dec 2015) for import practice

**Must-know functions:**
- `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`
- `XLOOKUP` (default to exact match, looks left/right, has if_not_found)
- `IF`, `IFS`, `IFERROR`
- Text: `TRIM`, `LEFT`, `RIGHT`, `MID`, `TEXTJOIN`, `PROPER`
- Dates: `TODAY`, `EOMONTH`, `NETWORKDAYS`

**Interview tip:** Be ready to explain why XLOOKUP > VLOOKUP.

### Phase 3: PivotTables & Visualization (2 days)
**Focus:** Summarizing data quickly and creating clear charts.

**Practice files:**
- `Excel102Exercises.xlsx`
- `Excel-103-Advanced-ExerciseFile-01.xlsx`
- `ManagingAndSummarizingLargeExcelDatasets-01.pdf` (reference)
- Orders CSVs (`Orders_2025-*.csv`)

**Key skills:**
- Create PivotTable from a Table
- Group dates, show values as % of total
- Slicers + Timeline
- PivotCharts
- Calculated fields (basic)

### Phase 4: Power Query — Highest ROI (3-5 days)
**Focus:** Repeatable data import, cleaning, combining. This is what separates modern analysts.

**Practice files:**
- `Orders_2025-10.csv`, `Orders_2025-11.csv`, `Orders_2025-12.csv` (append them)
- `SalesData-TEXT-IMPORT.txt`
- Monthly sales .txt files
- `CleaningUpData.xlsx`
- `NorthwindDB-IMPORT.zip` (optional)

**Core steps to practice:**
- Data → Get Data → From File / From Folder
- Promote headers, change data types, remove nulls/duplicates
- Split columns, extract text, unpivot
- Append multiple monthly files
- Merge (join) tables
- Load to Table or Data Model
- Refresh when source changes

**Goal:** Build a query that cleans and combines the Orders CSVs, then refresh it after editing a source file.

### Phase 5: Dynamic Arrays (2 days)
**Focus:** Modern formula engine that spills results.

**Practice files:**
- `Excel365Functions-01.xlsx`
- Any cleaned Orders or sales data

**Key functions:**
- `FILTER` — return matching rows
- `UNIQUE` — distinct lists
- `SORT` / `SORTBY` — sorted results
- `SEQUENCE` — generate numbers
- Spill operator `#` (e.g. `=SUM(E2#)`)

**Example:** `=SORT(FILTER(Orders, Orders[Region]="West"))`

### Phase 6: Power Pivot + Basic DAX (Optional Advanced, 2-3 days)
**Focus:** Multi-table models and measures (similar concepts to Power BI).

**Practice files:**
- `CustomersOrders-01.accdb` or related data
- Build simple relationships

**Start with:**
- Load cleaned tables to Data Model via Power Query
- Create relationships
- Basic measures: `SUM`, `DISTINCTCOUNT`, simple `CALCULATE`

---

## Quick Interview Prep Checklist

- [ ] Explain XLOOKUP vs VLOOKUP
- [ ] Build a SUMIFS with multiple conditions
- [ ] Create a PivotTable with grouping + slicer from scratch
- [ ] Clean and append 2-3 CSVs with Power Query, then refresh
- [ ] Use FILTER + UNIQUE to create a dynamic list
- [ ] Convert data to Table and use structured references

## Suggested Weekly Schedule (Part-time)

| Week | Focus | Deliverable |
|------|-------|-------------|
| 1 | Foundations + Core Formulas + XLOOKUP | Clean budget + lookup sheet |
| 2 | PivotTables + Charts | Summary report with slicers |
| 3 | Power Query | Refreshable combined Orders report |
| 4 | Dynamic Arrays + review | Mini dashboard using FILTER/UNIQUE + Pivot |

## Resources in This Repo

- Practice workbooks: Excel101 / 102 / 103 series + COMPLETED versions
- `Excel365Functions-01.xlsx` — modern functions
- Orders CSVs — perfect for Power Query append practice
- PDFs: Advanced functions, large datasets, charts
- VBA files: Available but treat as secondary (only after Power Query)

**Start here:** Open `Excel101ExtraPractice-01.xlsx` and convert ranges to Tables, then move to `Excel365Functions-01.xlsx`.

---

*Built for practical, interview-ready, industry-relevant Excel skills. Update as you complete phases.*
