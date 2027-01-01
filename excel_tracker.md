# Excel Tracker: 25-Day Plan to Industrial and Production-Level Excel

A 25-day plan for mastering **modern, production-grade Excel** with the material in this repo ([yash9614/xlr__](https://github.com/yash9614/xlr__)). Each day lists the source files to open, the specific concepts and formulas to learn, hands-on must-dos, and interview questions with answers you can reveal after trying them yourself. The plan follows the phases in the repo's [README](https://github.com/yash9614/xlr__/blob/main/README.md) and [LEARNING_PATH](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md), then goes further into the habits production workbooks need: layered workbook design, refreshable Power Query pipelines, a Data Model with DAX, reconciliation checks, auditing, performance and governance.

Days are numbered **Day 1** to **Day 25** with no calendar dates, so you can start whenever you like and pause without falling behind a schedule.

## How to use this tracker

**Daily loop (about 1.5–2.5 hours)**

1. **Warm-up (10 min):** redo one must-do from the day before without looking at your earlier work.
2. **Study (30–45 min):** open the day's source files and read the day's concepts. Work through the exercise sheets yourself before opening the matching `COMPLETED-` workbook.
3. **Must-dos (45–75 min):** do the hands-on tasks in Excel. Save your work as a copy (for example `practice/Day07_text_functions.xlsx`) so the original files stay unchanged.
4. **Interview questions (15–20 min):** answer each question out loud as if in an interview, then open the answer toggle to check yourself.
5. **End-of-day check (5 min):** answer the self-check. If you can't, revisit the concepts before moving on. Tick the boxes you finished and update the progress table.

**Legend**

- `- [ ]` not done yet; change it to `- [x]` when done.
- **Repo file:** links go to the file on GitHub (`blob/main`). Download the file (or clone the repo) and work on a local copy.
- **Zip:** the attached course zip holds the same practice files in a `claide/` folder. It is a copy of this repo from its first commit, so it has every practice file but not `README.md` or `LEARNING_PATH.md`. Where a day says "zip: `claide/...`", it means the same file as the linked repo file, so use whichever copy you have locally.
- **Concepts** are checkboxes too: tick a concept once you can explain it and use it in a formula or tool without looking it up.
- **Interview questions** have the answer hidden in a toggle. Try first, then click to reveal.
- The checkboxes in the [Production Excel Standards](#production-excel-standards--must-do-checklist) section at the bottom are a reference checklist and are not counted in the progress table.
- Extra practice: [Additional practice datasets](practice_datasets.md) lists larger files from [yash9614/dapz](https://github.com/yash9614/dapz). At the end, sign off with the one-page [Production Workbook Checklist](production_workbook_checklist.md) and try the [scenario interview prompts](#scenario-interview-prompts-choosing-the-right-tool). The extra must-dos and interview questions added for these are counted in the progress table.

**What the material covers**

| Group | Files | Used on |
| --- | --- | --- |
| Guides | [README.md](https://github.com/yash9614/xlr__/blob/main/README.md), [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md) | Day 1, Day 25 |
| Foundations | [MonthlyBudget-Template-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Template-01.xlsx), [MonthlyBudget-Formatting-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Formatting-01.xlsx), [MonthlyBudget-Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Functions-01.xlsx), [MonthlyBudget-ReferenceTypes-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-ReferenceTypes-01.xlsx), [MonthlyBudgetCOMPLETE-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudgetCOMPLETE-01.xlsx), [MathematicalFormulas-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MathematicalFormulas-01.xlsx), [OrderOfOperation-01.xlsx](https://github.com/yash9614/xlr__/blob/main/OrderOfOperation-01.xlsx), [Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel101ExtraPractice-01.xlsx), [COMPLETED-Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel101ExtraPractice-01.xlsx), [CommonExcelWindowsShortcuts-01.pdf](https://github.com/yash9614/xlr__/blob/main/CommonExcelWindowsShortcuts-01.pdf), [EXCEL+FUNCTIONS.pptx](https://github.com/yash9614/xlr__/blob/main/EXCEL%2BFUNCTIONS.pptx) | Days 1–3 |
| Lists, Tables, sorting | [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx), [COMPLETED-Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel102ExtraPractice-01.xlsx), [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx), [ManagingAndSummarizingLargeExcelDatasets-01.pdf](https://github.com/yash9614/xlr__/blob/main/ManagingAndSummarizingLargeExcelDatasets-01.pdf) | Days 4–5, 11–13 |
| Formulas and lookups | [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx), [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx), [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx), [MasterExcelAdvancedFunctionsFormulas-01.pdf](https://github.com/yash9614/xlr__/blob/main/MasterExcelAdvancedFunctionsFormulas-01.pdf), [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) | Days 6–10, 14 |
| Modern 365 functions | [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx) | Days 8, 9, 15 |
| Charts | [PresentingDataEffectivelywithExcelCharts-01.pdf](https://github.com/yash9614/xlr__/blob/main/PresentingDataEffectivelywithExcelCharts-01.pdf) | Days 3, 13 |
| Power Query sources | [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv), [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt), monthly `*2015Sales.txt` files, [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx), [NorthwindDB-IMPORT.zip](https://github.com/yash9614/xlr__/blob/main/NorthwindDB-IMPORT.zip), [CustomersOrders-01.accdb](https://github.com/yash9614/xlr__/blob/main/CustomersOrders-01.accdb) | Days 16–19 |
| What-if and protection | Sheets *Goal Seek*, *Solver*, *Data Table*, *Scenarios*, *Worksheet Protection* in [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx) | Days 14, 20 |
| VBA (secondary) | `COM-*.xlsm`, [QuarterlyReport.xlsm](https://github.com/yash9614/xlr__/blob/main/QuarterlyReport.xlsm), [SortingRecords.xlsm](https://github.com/yash9614/xlr__/blob/main/SortingRecords.xlsm), [ExcelMacrosAndVBA-PP.pptx](https://github.com/yash9614/xlr__/blob/main/ExcelMacrosAndVBA-PP.pptx), [AddSheetError-Solution-01.txt](https://github.com/yash9614/xlr__/blob/main/AddSheetError-Solution-01.txt) | Day 21 |
| Python in Excel (optional) | [Excel-103-Python-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Python-01.xlsx) | Day 21 |

| Extra datasets (dapz, optional) | [FoodMart CSV files](practice_datasets.md#1-foodmart-csv-files-star-schema), [NYCCollisions.xlsx](practice_datasets.md#2-nyccollisionsxlsx-large-pivottable-practice), [PivotTable Case Studies](practice_datasets.md#3-pivottable-case-studies-workbook), [LAXFlights.xlsx](practice_datasets.md#4-laxflightsxlsx-lookups-and-pivottables) | Days 11, 12, 18, 21, 25 |

Duplicate copies in the repo: `AutomateSumFunction (1).xlsx`, `InsertingAndFormattingText (1).xlsx`, `CustomersOrders-01 (1).accdb`, `Orders_2025-10 (1).csv`, `Orders_2025-11 (1).csv` and `Orders_2025-12 (1).csv`. The three `(1)` CSVs are byte-identical to the originals; the other `(1)` copies differ slightly. Use the originals unless a day says otherwise.

## Progress

| Day | Phase | Must-dos | Concepts | Interview questions | Notes |
| --- | --- | --- | --- | --- | --- |
| [Day 1](#day-1-setup-navigation-shortcuts-and-formula-basics) | 1. Foundations | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 2](#day-2-cell-references-formatting-and-number-formats) | 1. Foundations | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 3](#day-3-templates-conditional-formatting-and-first-charts) | 1. Foundations | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 4](#day-4-excel-tables-structured-references-and-list-design) | 2. Lists, Tables & hygiene | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 5](#day-5-sorting-filtering-duplicates-subtotals-and-data-validation) | 2. Lists, Tables & hygiene | 0 / 6 | 0 / 6 | 0 / 4 |  |
| [Day 6](#day-6-logical-functions-if-nested-if-ifs-and-or-switch-and-iferror) | 3. Core formulas & lookups | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 7](#day-7-conditional-aggregation-countifs-sumifs-averageifs-database-functions-and-3d-references) | 3. Core formulas & lookups | 0 / 6 | 0 / 6 | 0 / 4 |  |
| [Day 8](#day-8-text-functions-and-cleaning-text) | 3. Core formulas & lookups | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 9](#day-9-lookups-vlookup-hlookup-indexmatch-and-xlookup) | 3. Core formulas & lookups | 0 / 6 | 0 / 6 | 0 / 5 |  |
| [Day 10](#day-10-date-and-time-functions) | 3. Core formulas & lookups | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 11](#day-11-pivottables-building-summarizing-and-grouping) | 4. PivotTables & charts | 0 / 7 | 0 / 7 | 0 / 4 |  |
| [Day 12](#day-12-pivottable-dashboards-slicers-timelines-calculated-fields-and-pivotcharts) | 4. PivotTables & charts | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 13](#day-13-charts-that-communicate-and-presenting-results) | 4. PivotTables & charts | 0 / 6 | 0 / 8 | 0 / 4 |  |
| [Day 14](#day-14-formula-auditing-protection-and-named-ranges) | 5. Auditing & what-if | 0 / 5 | 0 / 6 | 0 / 4 |  |
| [Day 15](#day-15-dynamic-arrays-filter-unique-sort-sortby-sequence-and-spill-ranges) | 6. Dynamic arrays | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 16](#day-16-power-query-basics-importing-text-csv-and-excel-sources) | 7. Power Query | 0 / 5 | 0 / 7 | 0 / 4 |  |
| [Day 17](#day-17-power-query-cleaning-and-transforming) | 7. Power Query | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 18](#day-18-power-query-append-merge-folder-imports-and-refresh) | 7. Power Query | 0 / 8 | 0 / 7 | 0 / 4 |  |
| [Day 19](#day-19-production-power-query-parameters-staging-queries-data-quality-checks-and-m-basics) | 7. Power Query | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 20](#day-20-what-if-analysis-goal-seek-solver-data-tables-and-scenario-manager) | 5. Auditing & what-if | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 21](#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness) | 8. Data Model & DAX | 0 / 10 | 0 / 9 | 0 / 8 |  |
| [Day 22](#day-22-production-workbook-architecture-and-advanced-formulas-let-lambda) | 9. Production & governance | 0 / 6 | 0 / 7 | 0 / 4 |  |
| [Day 23](#day-23-capstone-end-to-end-production-orders-report) | 9. Production & governance | 0 / 7 | 0 / 6 | 0 / 4 | Capstone |
| [Day 24](#day-24-auditing-performance-tuning-governance-and-version-hygiene) | 9. Production & governance | 0 / 7 | 0 / 7 | 0 / 4 |  |
| [Day 25](#day-25-timed-excel-case-study-and-full-mock-interview) | 10. Case study & mock interview | 0 / 7 | 0 / 6 | 0 / 4 | Timed case + mock interview |
| [Scenario prompts](#scenario-interview-prompts-choosing-the-right-tool) | 10. Case study & mock interview | – | – | 0 / 8 | Choosing the right tool |
| **Total** | 10 phases | **0 / 153** | **0 / 167** | **0 / 113** | |

Must-do, concept and interview question totals count the checkboxes in that day's Must-dos, Specific concepts & formulas, and 🎯 Interview questions sections. Source material lists and end-of-day checks are not counted.

---

## Pathway to Master Industrial & Production-Level Excel

The pathway follows the repo's own phases ([README.md](https://github.com/yash9614/xlr__/blob/main/README.md), [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md)) and adds the production practices that course files don't cover on their own.

| Phase | Days | Focus | Material from this repo (and the zip's `claide/` folder) | Production-level skills added |
| --- | --- | --- | --- | --- |
| 1. Foundations and clean habits | 1–3 | Navigation, shortcuts, formula basics, references, formatting, templates, first charts | MonthlyBudget series, MathematicalFormulas, OrderOfOperation, Excel101 extra practice + COMPLETED, shortcuts PDF, EXCEL+FUNCTIONS deck, charts PDF | Working on copies, keeping originals untouched, templates with formulas in place |
| 2. Lists, Tables and data hygiene | 4–5 | Proper list design, Excel Tables, structured references, sorting, filtering, duplicates, subtotals, data validation | Excel102 extra practice + COMPLETED, Excel102Exercises, large datasets PDF | Structured Table references everywhere, counting rows before/after duplicate removal, validated inputs |
| 3. Core formulas and lookups | 6–10 | IF/IFS/SWITCH, SUMIFS family, text cleaning, lookups (XLOOKUP first), dates | Excel103 extra practice + COMPLETED, Excel 103 advanced file, Excel365Functions, Customers-01, advanced functions PDF, Orders CSVs | IFNA over blanket IFERROR, lookup trap testing, documented handling of blanks |
| 4. PivotTables and visualization | 11–13 | PivotTables, grouping, slicers, timelines, PivotCharts, dashboards, chart design | Excel102 extra practice (PivotTable and dashboard sheets) + COMPLETED, Excel102Exercises, large datasets PDF, charts PDF | Tables as Pivot sources, GETPIVOTDATA KPIs, charts that state the message |
| 5. Reliability: auditing, protection and what-if | 14, 20 | Formula auditing, named ranges, protection, Goal Seek, Solver, data tables, scenarios | Excel 103 advanced file (Formula Auditing, Worksheet Protection, Goal Seek, Solver, Data Table, Scenarios), Excel103 data table sheets | Finding planted errors, protecting formula sheets, documenting assumptions |
| 6. Dynamic arrays and modern formulas | 15 | FILTER, UNIQUE, SORT, SORTBY, SEQUENCE, spill ranges | Excel365Functions, LEARNING_PATH Dynamic Report challenge | Dynamic drop-downs, spill-based reports |
| 7. Power Query ETL pipelines | 16–19 | Import, clean, unpivot, append, folder combine, merge, refresh, parameters, staging, checks | Orders CSVs, SalesData-TEXT-IMPORT, monthly 2015 sales text files, CleaningUpData, NorthwindDB-IMPORT.zip, CustomersOrders-01.accdb | Parameters for paths, staging queries, data-quality check queries, refresh tests |
| 8. Data Model and DAX | 21 | Relationships, star schema, measures, CALCULATE | CustomersOrders-01.accdb, NorthwindDB-IMPORT.zip, CustomerInfo/OrderInfo Tables, FoodMart CSVs from dapz; VBA and Python files as secondary awareness | Measures instead of repeated lookups, relationship checks |
| 9. Production dashboards, auditing, performance and governance | 22–24 | Layered architecture, LET/LAMBDA, capstone build, auditing, performance, version hygiene | Your outputs from earlier days, Orders CSVs, Transactions table | Raw / Staging / Calc / Output / Checks layers, reconciliation, volatile-function hygiene, protection, change logs |
| 10. Capstone review and interview mastery | 25 | Timed case study, mock interview, gap review | Transactions table, monthly sales text files, README interview checklist | Explaining trade-offs and presenting findings |

**Production-level skills beyond the basic course files, and where they appear**

- Separating **Raw / Staging / Calc / Output / Checks** layers: Days 19, 22, 23.
- **Structured Table references** instead of fixed ranges: Days 4, 7, 15, 22.
- Avoiding **volatile functions** (`OFFSET`, `INDIRECT`, `TODAY`, `NOW`) at scale: Day 24 (the COMPLETED 103 VLOOKUP sheet uses `OFFSET`).
- **`LET` / `LAMBDA`** for readable, reusable logic: Day 22.
- **Power Query** staging, parameters, folder imports and refresh tests: Days 18, 19, 23.
- **Error checks and reconciliation sheets**: Days 17, 19, 23, 24.
- **Auditability and documentation**: Days 14, 22, 24.
- **Version hygiene** (clear names, change logs, careful handling of duplicate "(1)" copies): Days 1, 24.

---

## Day 1: Setup, navigation, shortcuts and formula basics

**Phase 1 · Foundations and clean habits**

### Day 1 · Source material

- [README.md](https://github.com/yash9614/xlr__/blob/main/README.md): the modern Excel priority order and what to skip (heavy VBA, VLOOKUP as the primary lookup, legacy Ctrl+Shift+Enter arrays).
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): file-to-phase mapping.
- [CommonExcelWindowsShortcuts-01.pdf](https://github.com/yash9614/xlr__/blob/main/CommonExcelWindowsShortcuts-01.pdf): navigation and ribbon shortcuts.
- [EXCEL+FUNCTIONS.pptx](https://github.com/yash9614/xlr__/blob/main/EXCEL%2BFUNCTIONS.pptx): the three parts of a function (`=`, function name, arguments).
- [MathematicalFormulas-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MathematicalFormulas-01.xlsx): sheets *Addition*, *Multiplication*, *Paycheck*, *Travel Time*, *Total Bill*.
- [OrderOfOperation-01.xlsx](https://github.com/yash9614/xlr__/blob/main/OrderOfOperation-01.xlsx): subtotal, tax and total of a bill.
- Zip: `claide/CommonExcelWindowsShortcuts-01.pdf`, `claide/MathematicalFormulas-01.xlsx`, `claide/OrderOfOperation-01.xlsx`.

### Day 1 · Specific concepts & formulas

- [ ] **Workbook anatomy:** workbooks, worksheets, rows, columns, cells and ranges (`A1:F10`); the Name Box; moving with `Ctrl+Arrow`, `Ctrl+Home`, `Ctrl+End` and `Ctrl+Page Down`/`Ctrl+Page Up` between sheets.
- [ ] **Function syntax:** `=FUNCTION(argument1, argument2, ...)`; required vs optional arguments (square brackets in the ScreenTip); the Insert Function dialog.
- [ ] **Basic aggregation:** `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT` (numbers only) vs `COUNTA` (non-empty cells) vs `COUNTBLANK`.
- [ ] **Operators and order of operations:** parentheses, then exponents (`^`), then `*` and `/`, then `+` and `-`, left to right. `=2+3*4` gives 14, `(2+3)*4` gives 20.
- [ ] **Entering and editing:** `Enter` vs `Tab`, `F2` to edit, `Esc` to cancel, fill handle and `Ctrl+D`/`Ctrl+R` to fill, AutoSum `Alt+=`.
- [ ] **File types:** `.xlsx` (no macros), `.xlsm` (macros), `.csv` (plain text, no formulas or formatting), `.txt` (delimited text). Save practice copies as `.xlsx`.

### Day 1 · Must-dos (hands-on production tasks)

- [ ] Create a local working folder `excel_practice/` with subfolders `raw/` (copies of the repo files) and `practice/` (your work). Never edit the originals.
- [ ] In [MathematicalFormulas-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MathematicalFormulas-01.xlsx), complete all five sheets with formulas, not typed numbers: total packages (`SUM`), item totals (`Price * Quantity`), paycheck gross pay and savings, travel time (`Distance / Speed + Rest Time`), and bill subtotal, tax and total.
- [ ] In [OrderOfOperation-01.xlsx](https://github.com/yash9614/xlr__/blob/main/OrderOfOperation-01.xlsx), compute the total with one formula that applies 8% tax to the subtotal, and check it against `=SUBTOTAL + SUBTOTAL * TAX`.
- [ ] Practise 15 shortcuts from the shortcuts PDF until you can use them without looking, including `Ctrl+Arrow`, `Ctrl+Shift+Arrow`, `Alt+=`, `F2` and `Ctrl+S`.
- [ ] Open each `.xlsm` file's name in the file list and note which files contain macros; write one line on why production data cleaning should prefer Power Query over macros (see README).

### Day 1 · 🎯 Interview questions

- [ ] **What is the difference between `COUNT`, `COUNTA` and `COUNTBLANK`?**
  <details><summary>Answer</summary>

  `COUNT` counts cells with numbers (dates count as numbers). `COUNTA` counts every non-empty cell, including text, errors and formulas that return `""`. `COUNTBLANK` counts empty cells and also cells whose formula returns `""`. In production checks, `COUNTA` on a key column vs the expected row count is a quick completeness test.
  </details>
- [ ] **What does `=10+5*2^2` return, and how do you control the order?**
  <details><summary>Answer</summary>

  30. Exponent first (`2^2 = 4`), then multiplication (`5*4 = 20`), then addition (`10+20`). Use parentheses to force a different order.
  </details>
- [ ] **Why should raw data never be overwritten while cleaning?**
  <details><summary>Answer</summary>

  Keeping an untouched raw layer makes the work reproducible and auditable: you can trace any output number back to the source, rerun the cleaning when the source changes, and prove what changed. Production workbooks separate Raw, Staging, Calc and Output sheets (or keep raw files outside the workbook and load them with Power Query).
  </details>
- [ ] **What is the difference between `.xlsx`, `.xlsm` and `.csv`?**
  <details><summary>Answer</summary>

  `.xlsx` is the standard workbook with sheets, formulas and formatting but no macros. `.xlsm` is the same but can store VBA macros. `.csv` is plain delimited text: one table, no formulas, no formatting, no multiple sheets, and it can lose leading zeros or change date formats when opened by double-clicking. Import CSVs with Power Query to control types.
  </details>

### Day 1 · End-of-day check

Can you explain the three parts of a function, predict the result of a mixed-operator formula, and name the shortcut that jumps to the edge of a data region? If yes, tick the day in the progress table.

---

## Day 2: Cell references, formatting and number formats

**Phase 1 · Foundations and clean habits**

### Day 2 · Source material

- [MonthlyBudget-Formatting-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Formatting-01.xlsx): the unformatted budget (Feb–May 2026, Total and Percent columns).
- [MonthlyBudget-Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Functions-01.xlsx) and [MonthlyBudget-ReferenceTypes-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-ReferenceTypes-01.xlsx): totals and summary rows.
- [MonthlyBudgetCOMPLETE-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudgetCOMPLETE-01.xlsx): the finished version with `H5 = G5/$G$10` and a chart.
- [MasterExcelAdvancedFunctionsFormulas-01.pdf](https://github.com/yash9614/xlr__/blob/main/MasterExcelAdvancedFunctionsFormulas-01.pdf): relative vs absolute vs mixed references, `F4`.
- Zip: `claide/MonthlyBudget-*.xlsx`, `claide/MasterExcelAdvancedFunctionsFormulas-01.pdf`.

### Day 2 · Specific concepts & formulas

- [ ] **Relative references (`A1`):** change when the formula is copied.
- [ ] **Absolute references (`$A$1`):** stay fixed when copied; use for rates, goals and grand totals.
- [ ] **Mixed references (`A$1`, `$A1`):** lock only the row or only the column; `F4` cycles through the four states while editing a reference.
- [ ] **Percent of total:** `=G5/$G$10`, filled down, formatted as Percent.
- [ ] **Number formats vs values:** formatting changes how a value looks, not the stored value. Currency, Percent, dates (stored as serial numbers), and text vs numbers.
- [ ] **Formatting tools:** fonts, fills, borders, alignment, column width, Format Painter, cell styles, and `Paste Special` (values, formats, formulas).

### Day 2 · Must-dos (hands-on production tasks)

- [ ] Format [MonthlyBudget-Formatting-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Formatting-01.xlsx): month headers as "MMM YYYY", amounts as currency, a bold header row, borders and a clear title.
- [ ] In [MonthlyBudget-Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Functions-01.xlsx), add row totals (`G5:G9`), column totals (row 10) and the AVERAGE, MIN, MAX and COUNT rows.
- [ ] In [MonthlyBudget-ReferenceTypes-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-ReferenceTypes-01.xlsx), fill the Percent column with `=G5/$G$10` and explain why `$G$10` needs both dollar signs.
- [ ] Build a small multiplication grid (1–10 by 1–10) using one formula with mixed references (`=$A2*B$1`) to prove you understand mixed references.
- [ ] Compare your budget with [MonthlyBudgetCOMPLETE-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudgetCOMPLETE-01.xlsx) and list any differences.

### Day 2 · 🎯 Interview questions

- [ ] **Explain relative, absolute and mixed references with an example.**
  <details><summary>Answer</summary>

  `A1` is relative: copied one column right it becomes `B1`. `$A$1` is absolute: it never changes. `$A1` locks the column and `A$1` locks the row. Example: a percent-of-total formula `=G5/$G$10` needs the grand total locked so it stays on `$G$10` when filled down.
  </details>
- [ ] **A cell shows 15% but the formula bar shows 0.15. Which is the real value?**
  <details><summary>Answer</summary>

  0.15. Number formats only change the display. Calculations always use the stored value, which is why multiplying by a cell formatted as 15% multiplies by 0.15.
  </details>
- [ ] **You paste a column of formulas into another workbook and get wrong results. What happened and how do you avoid it?**
  <details><summary>Answer</summary>

  Relative references shifted, or the formulas pointed to the source workbook. Use `Paste Special > Values` when you only need results, or lock references with `$` before copying. For hand-offs, paste values into an Output sheet so recipients can't break formulas.
  </details>
- [ ] **Why is a number stored as text a problem, and how do you spot it?**
  <details><summary>Answer</summary>

  Text numbers are ignored by `SUM` and can fail lookups against real numbers. They are often left-aligned, show a green triangle, or are flagged by `ISNUMBER` returning FALSE. Fix them with `VALUE`, `--`, Paste Special > Multiply by 1, or by setting the type in Power Query.
  </details>

### Day 2 · End-of-day check

Can you write a percent-of-total formula that fills down correctly, and explain why formatting never changes a stored value?

---

## Day 3: Templates, conditional formatting and first charts

**Phase 1 · Foundations and clean habits**

### Day 3 · Source material

- [Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel101ExtraPractice-01.xlsx): sheets *Formatting Spread Sheet*, *Column Chart*, *Template*.
- [COMPLETED-Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel101ExtraPractice-01.xlsx): the solved version.
- [MonthlyBudget-Template-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudget-Template-01.xlsx) and [MonthlyBudgetCOMPLETE-01.xlsx](https://github.com/yash9614/xlr__/blob/main/MonthlyBudgetCOMPLETE-01.xlsx).
- [PresentingDataEffectivelywithExcelCharts-01.pdf](https://github.com/yash9614/xlr__/blob/main/PresentingDataEffectivelywithExcelCharts-01.pdf): creating charts, chart elements, templates, filtering and printing charts.
- Zip: `claide/Excel101ExtraPractice-01.xlsx`, `claide/PresentingDataEffectivelywithExcelCharts-01.pdf`.

### Day 3 · Specific concepts & formulas

- [ ] **Reusable templates:** a sheet with formulas already in place (like *Template*, where `F9=SUM(B9:E9)` and `G9=F9/$F$13`) so new data only needs to be typed in.
- [ ] **Conditional formatting:** highlight cell rules, top/bottom rules, data bars, color scales, and formula-based rules (for example `=$F9>10000`).
- [ ] **Chart basics:** select data, Insert chart, or `F11` for a chart sheet; column vs bar vs line vs pie and when each fits.
- [ ] **Chart elements:** titles, axis titles, legend, data labels, and Chart Design > Select Data to change the source.
- [ ] **Chart templates:** right-click a chart > Save as Template, then reuse the design.
- [ ] **Summary rows:** Average, Min and Max under a totals row, as in the 101 Template sheet.

### Day 3 · Must-dos (hands-on production tasks)

- [ ] Complete *Formatting Spread Sheet* in [Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel101ExtraPractice-01.xlsx): totals, percentage of sales, Average, Min and Max, with clean formatting.
- [ ] On *Column Chart*, create a clustered column chart of weekly sales by salesperson with a title, axis titles and data labels.
- [ ] Add conditional formatting to highlight each salesperson's best week, and a data bar on Total Sales.
- [ ] Turn your finished *Formatting Spread Sheet* into a reusable template: clear the input numbers but keep all formulas and formatting, then save a copy as `.xltx`.
- [ ] Check your work against [COMPLETED-Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel101ExtraPractice-01.xlsx).

### Day 3 · 🎯 Interview questions

- [ ] **When would you use a line chart instead of a column chart?**
  <details><summary>Answer</summary>

  Line charts suit trends over a continuous time axis (monthly revenue). Column or bar charts suit comparisons between categories (sales by region). Avoid pie charts for more than a few slices; a sorted bar chart is easier to read.
  </details>
- [ ] **How do you apply conditional formatting based on another column's value?**
  <details><summary>Answer</summary>

  Use a formula rule. Select the range, Conditional Formatting > New Rule > Use a formula, and write a formula relative to the top-left selected cell, for example `=$K2="Delayed"` to highlight whole rows. Lock the column with `$` so the rule checks the same column for every cell in the row.
  </details>
- [ ] **What is the benefit of saving a chart template?**
  <details><summary>Answer</summary>

  It applies the same colors, fonts, labels and layout to new charts in one step, which keeps recurring reports consistent and saves formatting time.
  </details>
- [ ] **A chart doesn't update when new rows are added below the data. Why?**
  <details><summary>Answer</summary>

  The chart's source is a fixed range. Put the data in an Excel Table (Ctrl+T) and build the chart from the Table, so new rows expand the source automatically.
  </details>

### Day 3 · End-of-day check

Can you build a chart with proper labels, write a formula-based conditional formatting rule, and explain why charts should be based on Tables?

---

## Day 4: Excel Tables, structured references and list design

**Phase 2 · Lists, Tables and data hygiene**

### Day 4 · Source material

- [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx): sheet *PRODUCT LIST* ("FORMAT AS TABLE"), Northwind product list.
- [COMPLETED-Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel102ExtraPractice-01.xlsx): the same sheet formatted as table `NW_Product_LIst`.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): tables `CustomerInfo` and `OrderInfo`.
- [ManagingAndSummarizingLargeExcelDatasets-01.pdf](https://github.com/yash9614/xlr__/blob/main/ManagingAndSummarizingLargeExcelDatasets-01.pdf): proper list design and Format as Table (`Ctrl+L`).
- Zip: `claide/Excel102ExtraPractice-01.xlsx`, `claide/Excel102Exercises.xlsx`.

### Day 4 · Specific concepts & formulas

- [ ] **Proper list design:** headers in the top row, no blank rows or columns inside the list, no merged cells in data or headers, one data type per column.
- [ ] **Creating a Table:** `Ctrl+T` (or `Ctrl+L`), "My table has headers"; rename it on the Table Design tab.
- [ ] **Table features:** filter buttons, banded rows, automatic expansion, calculated columns that fill down, Total Row.
- [ ] **Structured references:** `Table1[Revenue]` (column), `[@Revenue]` (same row), `Table1[[#Totals],[Revenue]]`, `Table1[#All]`, `Table1[#Headers]`.
- [ ] **Tables as formula sources:** `=SUM(tblTransactions[Revenue])` and `=SUMIF(tblTransactions[Region],"West",tblTransactions[Revenue])`, as used on *Transaction Summary*.
- [ ] **Pitfalls:** Tables can't overlap, can't contain merged cells, and can't be used on sheets shared in the old shared-workbook mode; duplicate headers get renamed.

### Day 4 · Must-dos (hands-on production tasks)

- [ ] Convert *PRODUCT LIST* in [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx) to a Table and rename it `tblProducts`.
- [ ] Add a calculated column `Stock Value` = `[Unit Price] * [Units In Stock]` and confirm it fills down automatically.
- [ ] Turn on the Total Row and show Sum for `Units In Stock` and Average for `Unit Price`.
- [ ] Add a new product row and confirm the Table, the calculated column and any formula referencing `tblProducts[...]` expand.
- [ ] In a new sheet, write `=SUM(tblProducts[Stock Value])` and `=COUNTIFS(tblProducts[Category],"Beverages",tblProducts[Discontinued],FALSE)` using structured references only.

### Day 4 · 🎯 Interview questions

- [ ] **Why use Excel Tables instead of plain ranges?**
  <details><summary>Answer</summary>

  Tables expand automatically when rows are added, fill calculated columns down, give readable structured references, keep formatting and filters together, and act as stable sources for PivotTables, charts and Power Query. That makes reports refreshable and less likely to miss new rows.
  </details>
- [ ] **What does `[@]` mean in a structured reference?**
  <details><summary>Answer</summary>

  It refers to the value in that column on the same row as the formula, for example `=[@Units]*[@UnitPrice]`. Older Excel versions show it as `[#This Row]`.
  </details>
- [ ] **What makes a list unsuitable for a PivotTable or Table?**
  <details><summary>Answer</summary>

  Missing or multi-row headers, blank rows or columns inside the data, merged cells, subtotals mixed into the data, and columns with mixed data types. Fix these first, ideally in Power Query.
  </details>
- [ ] **How do Tables help when a PivotTable is built on them?**
  <details><summary>Answer</summary>

  The PivotTable's source is the Table name, so when the Table grows, refreshing the PivotTable picks up the new rows without editing the source range.
  </details>

### Day 4 · End-of-day check

Can you create and rename a Table, write a structured-reference formula, and list the rules of proper list design?

---

## Day 5: Sorting, filtering, duplicates, subtotals and data validation

**Phase 2 · Lists, Tables and data hygiene**

### Day 5 · Source material

- [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx): *PRODUCT LIST (SORTING)*, *PRODUCT LIST (SORTING) PART 2*, *ORDERS (CUSTOM SORT)*, *PRODUCT LIST (FILTERING)*, *PRODUCT LIST (SUBTOTAL)*, *EMPLOYEE LIST (DUPLICATES)*, *PRODUCTS (SUBTOTAL FUNCTION)*.
- [COMPLETED-Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel102ExtraPractice-01.xlsx): solutions, including `H5 = SUBTOTAL(109,Table5[Unit Price])` and `I5 = SUBTOTAL(101,Table5[Unit Price])`.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *Employee Records* (contains duplicate rows), *Sort & Filter* (rental car status), *Subtotals*, *Buyers 2015*, *New Hires*.
- [ManagingAndSummarizingLargeExcelDatasets-01.pdf](https://github.com/yash9614/xlr__/blob/main/ManagingAndSummarizingLargeExcelDatasets-01.pdf): filtering, sorting, custom sort order, data validation.
- Zip: `claide/Excel102ExtraPractice-01.xlsx`, `claide/Excel102Exercises.xlsx`.

### Day 5 · Specific concepts & formulas

- [ ] **Multi-level sorting:** Sort dialog with several levels (for example Category A→Z, then Unit Price largest to smallest).
- [ ] **Custom list sort:** sort months or regions in a business order using a custom list (File > Options > Advanced > Edit Custom Lists).
- [ ] **Filters:** text, number and date filters, Top 10, filter by color, and search in the filter box; filtering hides rows, it doesn't delete them.
- [ ] **Remove Duplicates:** choose which columns define a duplicate; always count rows before and after, and work on a copy.
- [ ] **Subtotal feature vs `SUBTOTAL` function:** Data > Subtotal inserts outline rows; `SUBTOTAL(function_num, ref)` ignores rows hidden by filters, and 101–111 also ignore manually hidden rows (109 = SUM, 101 = AVERAGE, 103 = COUNTA).
- [ ] **Data validation:** lists (drop-downs), whole number/decimal/date limits, custom formulas, input messages and error alerts.

### Day 5 · Must-dos (hands-on production tasks)

- [ ] Sort *PRODUCT LIST (SORTING)* by Category, then by Unit Price descending; on *ORDERS (CUSTOM SORT)*, sort by a custom Ship Via or month order.
- [ ] On *PRODUCT LIST (FILTERING)*, filter to Beverages that are not discontinued and have Units In Stock below Reorder Level.
- [ ] On *EMPLOYEE LIST (DUPLICATES)*, count rows, remove exact duplicates on a copy, and record how many rows were removed; then check for duplicate Employee IDs that are not exact duplicates.
- [ ] On *PRODUCTS (SUBTOTAL FUNCTION)*, reproduce `=SUBTOTAL(109,Table5[Unit Price])` and `=SUBTOTAL(101,Table5[Unit Price])`, filter the Table, and compare with `SUM` and `AVERAGE`.
- [ ] On *Employee Records* in [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx), add data validation drop-downs for Dept and Location, then find and remove the duplicate employee rows.
- [ ] Use Data > Subtotal on the *Subtotals* sheet (sorted by Salesperson) to show sales totals per salesperson, then remove the subtotals.

### Day 5 · 🎯 Interview questions

- [ ] **What is the difference between `SUM` and `SUBTOTAL`?**
  <details><summary>Answer</summary>

  `SUM` adds every cell in the range. `SUBTOTAL` ignores rows hidden by a filter (and with function numbers 101–111, also manually hidden rows), and it ignores other `SUBTOTAL` results inside its range, so nested subtotals aren't double counted. Use it for totals that should follow the current filter.
  </details>
- [ ] **How do you remove duplicates safely in a production file?**
  <details><summary>Answer</summary>

  Work on a copy or, better, remove duplicates in Power Query so the step is repeatable. Count rows before and after, decide which columns define a duplicate (whole row vs key columns), and check for key duplicates with conflicting values before deleting anything.
  </details>
- [ ] **How would you restrict a column so users can only enter regions from a list?**
  <details><summary>Answer</summary>

  Data Validation > List, with the source being a range or Table column of allowed regions (a Table source expands as the list grows). Add an error alert that stops invalid entries.
  </details>
- [ ] **Why is sorting a partial selection dangerous?**
  <details><summary>Answer</summary>

  If only some columns are selected, rows get reordered in those columns but not the others, silently mismatching records. Always sort from inside the full list or Table, and keep a stable ID column so the original order can be restored.
  </details>

### Day 5 · End-of-day check

Can you explain when `SUBTOTAL` differs from `SUM`, remove duplicates without losing data silently, and set up a drop-down list?

---
## Day 6: Logical functions: IF, nested IF, IFS, AND, OR, SWITCH and IFERROR

**Phase 3 · Core formulas and lookups**

### Day 6 · Source material

- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *IF FUNCTION 01 Practice* (project status) and *CONCATENATE Practice* (status plus overdue flag).
- [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx): solutions, including `=IF(C10=1,"COMPLETE",IF(C10>0,"IN PROGRESS","NOT STARTED"))`.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Emp Commission*, *IF Function* (goal met and bonus status).
- [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx): *SWITCH FUNCTION* (invoices with Days Overdue and Payment Method).
- [MasterExcelAdvancedFunctionsFormulas-01.pdf](https://github.com/yash9614/xlr__/blob/main/MasterExcelAdvancedFunctionsFormulas-01.pdf): IF and nesting.
- Zip: `claide/Excel103ExtraPractice-01.xlsx`, `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`, `claide/Excel365Functions-01.xlsx`.

### Day 6 · Specific concepts & formulas

- [ ] **IF:** `=IF(logical_test, value_if_true, value_if_false)`.
- [ ] **Nested IF:** `=IF(C10=1,"COMPLETE",IF(C10>0,"IN PROGRESS","NOT STARTED"))`; order the tests carefully because the first TRUE wins.
- [ ] **IFS:** `=IFS(C10=1,"COMPLETE", C10>0,"IN PROGRESS", TRUE,"NOT STARTED")`, a flatter alternative to nested IF.
- [ ] **AND / OR / NOT:** `=IF(AND(H5="YES", MIN(B5:E5)>=8000),"BONUS","NO BONUS")`.
- [ ] **SWITCH:** `=SWITCH(D2, "Credit Card","Card", "PayPal","Online", "Other")`; good for mapping codes to labels, with a default at the end.
- [ ] **Error handling:** `=IFERROR(formula, value_if_error)` and `IFNA` (only traps `#N/A`); `ISNUMBER`, `ISTEXT`, `ISBLANK` for checks. Don't hide real errors with IFERROR before you understand them.

### Day 6 · Must-dos (hands-on production tasks)

- [ ] Complete *IF FUNCTION 01 Practice* with nested IF, then rewrite it with `IFS`.
- [ ] On *CONCATENATE Practice*, build a status that adds " - OVERDUE" when the due date is before `TODAY()` and the project isn't complete, matching the COMPLETED workbook's logic.
- [ ] On *IF Function* in the advanced file, compute Totals, "Was Goal Met?" against the Monthly Goal in `I2` (absolute reference) and "Bonus Status" with `AND`.
- [ ] On *Emp Commission*, calculate Earned = Monthly Sales × Commission using the rate in `D2`.
- [ ] On *SWITCH FUNCTION*, classify each invoice into an aging bucket (for example Current, 1–30, 31–60, 60+) and map Payment Method to a payment type with `SWITCH`.

### Day 6 · 🎯 Interview questions

- [ ] **When would you use `IFS` instead of nested `IF`?**
  <details><summary>Answer</summary>

  `IFS` checks conditions in order and returns the result for the first TRUE one, without nesting, so it's easier to read and maintain. Use `TRUE` as the last condition for a default. Nested `IF` still works in older Excel versions without `IFS`.
  </details>
- [ ] **What is the difference between `IFERROR` and `IFNA`?**
  <details><summary>Answer</summary>

  `IFERROR` catches every error (`#N/A`, `#VALUE!`, `#REF!`, `#DIV/0!`, ...). `IFNA` catches only `#N/A`, so other errors still show. With lookups, `IFNA` is safer because it handles "not found" without hiding broken formulas.
  </details>
- [ ] **Why can wrapping every formula in `IFERROR(...,0)` be dangerous?**
  <details><summary>Answer</summary>

  It turns real problems (wrong references, bad data types, deleted columns) into zeros that look valid, so totals can be wrong without anyone noticing. Handle expected cases explicitly and keep error checks visible on a reconciliation sheet.
  </details>
- [ ] **Write a formula that returns "BONUS" only if the goal was met and every week was at least 8000.**
  <details><summary>Answer</summary>

  `=IF(AND(H5="YES", MIN(B5:E5)>=8000), "BONUS", "NO BONUS")`. `MIN` checks the lowest week, so if it is at least 8000, every week is.
  </details>

### Day 6 · End-of-day check

Can you write a three-way classification with both nested IF and IFS, and explain why IFNA is safer than IFERROR for lookups?

---

## Day 7: Conditional aggregation: COUNTIF(S), SUMIF(S), AVERAGEIF(S), database functions and 3D references

**Phase 3 · Core formulas and lookups**

### Day 7 · Source material

- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *SUMIF Practice* (movies: Gross, Year, Rating).
- [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx): `I8 = SUMIF(Table6[RATING],G8,Table6[GROSS])`, `J8 = COUNTIF(Table6[RATING],G8)`.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *SUMIF Function* (Month, Store #, SKU, Sales, Units) and *Transactions* table `tblTransactions` with *Transaction Summary*.
- [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx): *DSUM Function* and *OTHER DATABASE FUNCTIONS* (table `ORDER_DATA`).
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): sheets *2013*, *2014*, *2015* and *SUMMARY* (3D references).
- Zip: `claide/Excel103ExtraPractice-01.xlsx`, `claide/Excel102ExtraPractice-01.xlsx`, `claide/Excel102Exercises.xlsx`.

### Day 7 · Specific concepts & formulas

- [ ] **COUNTIF / SUMIF / AVERAGEIF:** `=SUMIF(range, criteria, [sum_range])`, for one condition.
- [ ] **COUNTIFS / SUMIFS / AVERAGEIFS:** multiple conditions joined with AND: `=SUMIFS(sum_range, criteria_range1, criteria1, criteria_range2, criteria2)`. Note SUMIFS puts the sum range first, SUMIF puts it last.
- [ ] **Criteria syntax:** `">=100"`, `"<>Closed"`, wildcards `*` and `?`, and cell references joined with `&`, like `">="&E2`.
- [ ] **OR conditions:** add several SUMIFS, or use `SUM(SUMIFS(sum_range, criteria_range, {"East","West"}))`.
- [ ] **Database functions:** `DSUM(database, field, criteria)`, `DCOUNT`, `DAVERAGE`, `DMAX`, `DMIN`; criteria live in a range with headers, rows are OR and columns are AND. Mostly legacy, but still seen in older files.
- [ ] **3D references:** `=SUM('2013:2015'!B4)` sums the same cell across consecutive sheets.

### Day 7 · Must-dos (hands-on production tasks)

- [ ] Complete *SUMIF Practice*: total gross and movie count by rating, then add totals by year with `SUMIFS` on rating and year together.
- [ ] On *SUMIF Function* in the advanced file, fill Total Units and Total Sales by Store # and by SKU, then add a two-condition version (Store # and Month) with `SUMIFS`.
- [ ] On *Transaction Summary*, check the existing formulas and add `COUNTIFS`, `AVERAGEIFS` and a SUMIFS for one region and one product.
- [ ] On *DSUM Function* and *OTHER DATABASE FUNCTIONS*, build a criteria range and compute DSUM, DCOUNT and DAVERAGE for Status = Closed, then reproduce the same results with SUMIFS, COUNTIFS and AVERAGEIFS.
- [ ] On *SUMMARY* in [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx), total circulation per town across 2013–2015 with a 3D reference.
- [ ] Fix the *Transaction Summary* "Top Sales Rep (by Revenue)" formula: it returns the rep of the single largest transaction, not the rep with the highest total revenue. Build a small rep summary with SUMIFS and return the top rep with `INDEX/MATCH` or `XLOOKUP` on `MAX`.

### Day 7 · 🎯 Interview questions

- [ ] **What is the difference between `SUMIF` and `SUMIFS`?**
  <details><summary>Answer</summary>

  `SUMIF(range, criteria, [sum_range])` handles one condition. `SUMIFS(sum_range, criteria_range1, criteria1, ...)` handles one or more conditions (AND) and lists the sum range first. `SUMIFS` ranges must be the same size.
  </details>
- [ ] **How do you use a "greater than" condition stored in a cell?**
  <details><summary>Answer</summary>

  Join the operator and the cell with `&`: `=SUMIFS(Sales, Amount, ">="&E2)`. Writing `">=E2"` would look for the literal text E2.
  </details>
- [ ] **How do you count distinct values with formulas?**
  <details><summary>Answer</summary>

  In Microsoft 365: `=COUNTA(UNIQUE(range))` or `=ROWS(UNIQUE(FILTER(range, range<>"")))`. Older approach: `=SUMPRODUCT(1/COUNTIF(range, range))`, which needs care with blanks.
  </details>
- [ ] **Why might a SUMIFS total not match a PivotTable total on the same data?**
  <details><summary>Answer</summary>

  Common causes: trailing spaces or different spelling in criteria, numbers stored as text, hidden filters (SUMIFS ignores filters, PivotTables respect them), date criteria comparing date-times, or criteria ranges of different sizes. Reconcile both against the raw total.
  </details>

### Day 7 · End-of-day check

Can you write a SUMIFS with three conditions, explain the argument order difference from SUMIF, and describe how to find the top rep by total revenue?

---

## Day 8: Text functions and cleaning text

**Phase 3 · Core formulas and lookups**

### Day 8 · Source material

- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *LEFT RIGHT MID Practice* (training codes like `EX-SF-2019-01`) and *CONCATENATE Practice*.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *LEFT RIGHT MID Functions* (SKUs like `ACM110WW`), *SEARCH Function* (full names), *CONCAT*, *Contact List* (messy names, companies and cities).
- [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx): *TEXTJOIN FUNCTION* (applicant skills) and *TEXTSPLIT FUNCTION* (contact info separated by commas).
- [MasterExcelAdvancedFunctionsFormulas-01.pdf](https://github.com/yash9614/xlr__/blob/main/MasterExcelAdvancedFunctionsFormulas-01.pdf): LEFT, MID, RIGHT.
- Zip: `claide/Excel365Functions-01.xlsx`, `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`.

### Day 8 · Specific concepts & formulas

- [ ] **LEFT / RIGHT / MID / LEN:** `=LEFT(A2,3)`, `=MID(A2,4,3)`, `=RIGHT(A2,2)`, `=LEN(A2)`.
- [ ] **FIND vs SEARCH:** both return a position; `FIND` is case-sensitive, `SEARCH` is not and allows wildcards. Combine with LEFT: `=LEFT(A2, SEARCH(" ", A2)-1)` for a first name.
- [ ] **Cleaning:** `TRIM` (removes extra spaces, but not non-breaking spaces), `CLEAN` (removes non-printable characters), `SUBSTITUTE(text, CHAR(160), " ")` for non-breaking spaces.
- [ ] **Case:** `UPPER`, `LOWER`, `PROPER`.
- [ ] **Joining:** `CONCAT`, `TEXTJOIN(delimiter, ignore_empty, ...)`, and `&`.
- [ ] **Splitting:** `TEXTSPLIT(text, col_delimiter, [row_delimiter])` spills parts into columns; `TEXTBEFORE` / `TEXTAFTER` return one part. Legacy alternative: Data > Text to Columns.
- [ ] **Text to numbers and display:** `VALUE`, `NUMBERVALUE`, `TEXT(value, "yyyy-mm")`.

### Day 8 · Must-dos (hands-on production tasks)

- [ ] On *LEFT RIGHT MID Practice*, split each training code into Class, Branch, Year and Level Code, then look up Level and Class Name from the small lookup tables.
- [ ] On *LEFT RIGHT MID Functions*, extract Supplier ID, Part # and Product Code from SKUs like `ACM110WW`, and count characters with `LEN`.
- [ ] On *SEARCH Function*, split full names into First Name and Last Name using `SEARCH`, `LEFT` and `RIGHT`.
- [ ] On *Contact List*, clean names, companies, cities and states with `TRIM`, `PROPER` and `UPPER`, and check for non-breaking spaces with `LEN` before and after cleaning.
- [ ] On *TEXTJOIN FUNCTION*, build Full Name and combine each applicant's skills into one comma-separated cell with `TEXTJOIN` and `FILTER` (or `TEXTJOIN` with `IF`).
- [ ] On *TEXTSPLIT FUNCTION*, split *Contact Info* into Name, Email, Phone and Position with one `TEXTSPLIT` formula per row, and trim the results.

### Day 8 · 🎯 Interview questions

- [ ] **How do you extract the first name from a full name in one cell?**
  <details><summary>Answer</summary>

  `=LEFT(A2, SEARCH(" ", A2)-1)`, or in Microsoft 365 `=TEXTBEFORE(A2, " ")`. Trim first if there may be leading spaces.
  </details>
- [ ] **`TRIM` didn't remove the spaces in an imported column. Why?**
  <details><summary>Answer</summary>

  The spaces may be non-breaking spaces (CHAR(160)), common in web or system exports. `TRIM` only removes normal spaces (CHAR(32)). Use `=TRIM(SUBSTITUTE(A2, CHAR(160), " "))`, or clean it in Power Query.
  </details>
- [ ] **What is the difference between `FIND` and `SEARCH`?**
  <details><summary>Answer</summary>

  `FIND` is case-sensitive and doesn't accept wildcards. `SEARCH` is case-insensitive and accepts `*` and `?`. Both return `#VALUE!` if the text isn't found.
  </details>
- [ ] **How do you combine all skills of one applicant into a single cell?**
  <details><summary>Answer</summary>

  `=TEXTJOIN(", ", TRUE, FILTER(E:E, A:A=H2))` lists the skills on rows where the Applicant ID matches. `TEXTJOIN` can also join a range and skip blanks.
  </details>

### Day 8 · End-of-day check

Can you split a code with LEFT/MID/RIGHT, clean hidden spaces, and use TEXTSPLIT and TEXTJOIN without help?

---

## Day 9: Lookups: VLOOKUP, HLOOKUP, INDEX/MATCH and XLOOKUP

**Phase 3 · Core formulas and lookups**

### Day 9 · Source material

- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *VLOOKUP FUNCTION Practice*, *INDEX MATCH FUNCTION Practice*, *CUSTOMER INFO* (table `CustomerInfo`).
- [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx): solutions, including a VLOOKUP whose column index is found with `MATCH` on the headers.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *VLOOKUP Function* + *Master Emp List*, *HLOOKUP Function* + *Master Inventory List*, *INDEX MATCH Functions* + *INDEX MATCH Master Emp List*.
- [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx): *XLOOKUP FUNCTION* (employee lookup and order lookup), *EMPLOYEE DATA* (`tblEmployeeData`), *ORDER DATA* (`tblOrderData`).
- [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx): table `CustomerInfo`.
- Zip: `claide/Excel365Functions-01.xlsx`, `claide/Customers-01.xlsx`.

### Day 9 · Specific concepts & formulas

- [ ] **VLOOKUP:** `=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`; always use `FALSE`/`0` for exact match unless doing a deliberate range lookup; it only looks to the right.
- [ ] **HLOOKUP:** `=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])` for data laid out in rows.
- [ ] **INDEX/MATCH:** `=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))`; looks left or right, and the column index doesn't break when columns are inserted.
- [ ] **XLOOKUP:** `=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode])`; exact match by default, returns whole rows or columns, can look left, has `if_not_found`, and can search last-to-first with `search_mode = -1`.
- [ ] **Approximate match:** VLOOKUP with TRUE needs the first column sorted ascending; XLOOKUP `match_mode` -1 or 1 gives next smaller/larger item (useful for tax or commission bands).
- [ ] **Lookup traps:** leading/trailing spaces, number vs text keys, duplicate keys (lookups return the first match), and inserted columns changing VLOOKUP's column index.

### Day 9 · Must-dos (hands-on production tasks)

- [ ] Complete *VLOOKUP FUNCTION Practice* with a Customer ID drop-down, returning Company Name, Address, City, Region, Postal Code and Country from `CustomerInfo`.
- [ ] Complete *INDEX MATCH FUNCTION Practice* and compare the formulas with the VLOOKUP versions.
- [ ] In the advanced file, fill *VLOOKUP Function* from *Master Emp List*, *HLOOKUP Function* from *Master Inventory List*, and *INDEX MATCH Functions* (INDEX, MATCH and combined).
- [ ] On *XLOOKUP FUNCTION* in [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx), look up employee details by Employee ID and the employee for each order, using `if_not_found` = "Not found".
- [ ] Build a lookup that returns a value to the left of the key (for example Last Name from E-mail in *Master Emp List*) with XLOOKUP and with INDEX/MATCH.
- [ ] Break a lookup on purpose: add a trailing space to a key, change a numeric ID to text, and duplicate a key. Note the error or wrong result each time, then fix it.

### Day 9 · 🎯 Interview questions

- [ ] **Why is XLOOKUP better than VLOOKUP?**
  <details><summary>Answer</summary>

  XLOOKUP defaults to exact match, can look left or right, has a built-in `if_not_found` argument, returns entire rows or columns, can search from the bottom up, and doesn't depend on a column index number, so inserted columns don't break it. VLOOKUP is still worth knowing for older files.
  </details>
- [ ] **What happens if you omit the last argument of VLOOKUP?**
  <details><summary>Answer</summary>

  It defaults to TRUE (approximate match), which needs the first column sorted ascending and can return a wrong value without an error if it isn't. Always pass FALSE or 0 for exact matches.
  </details>
- [ ] **A VLOOKUP returns `#N/A` even though the value is visible in the table. What do you check?**
  <details><summary>Answer</summary>

  Extra spaces, number stored as text vs real number, hidden characters, different spelling, or the lookup column not being the first column of `table_array`. Test with `LEN`, `ISNUMBER` and `EXACT`, and clean keys with TRIM.
  </details>
- [ ] **How do you return the last matching record instead of the first?**
  <details><summary>Answer</summary>

  `=XLOOKUP(value, lookup_array, return_array, , 0, -1)` searches last to first. With INDEX/MATCH, use `LOOKUP(2, 1/(lookup_range=value), return_range)`.
  </details>
- [ ] **How do you do a two-way lookup (row and column)?**
  <details><summary>Answer</summary>

  `=INDEX(data, MATCH(row_key, row_headers, 0), MATCH(col_key, col_headers, 0))`, or nest XLOOKUPs: `=XLOOKUP(col_key, col_headers, XLOOKUP(row_key, row_headers, data))`.
  </details>

### Day 9 · End-of-day check

Can you write the same lookup with VLOOKUP, INDEX/MATCH and XLOOKUP, and list four reasons a lookup fails?

---

## Day 10: Date and time functions

**Phase 3 · Core formulas and lookups**

### Day 10 · Source material

- [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv): `OrderDate`, `SLADueDate`, `ShippedDate` (blank when not shipped).
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *Order Info* (`OrderDate`, `RequiredDate`, `ShippedDate`) and *Employee Records* (`Hire Date`).
- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *CONCATENATE Practice* (due dates built with `TODAY()`).
- [README.md](https://github.com/yash9614/xlr__/blob/main/README.md): lists `TODAY`, `EOMONTH` and `NETWORKDAYS` as must-know date functions.
- Zip: `claide/Orders_2025-10.csv`, `claide/Orders_2025-11.csv`, `claide/Orders_2025-12.csv`.

### Day 10 · Specific concepts & formulas

- [ ] **Date serials:** Excel stores dates as serial day numbers counted from the start of 1900 (with the 1900 leap-year bug), so subtraction gives days; times are fractions of a day.
- [ ] **Today and now:** `TODAY()` and `NOW()` are volatile and recalculate on every change.
- [ ] **Parts:** `YEAR`, `MONTH`, `DAY`, `WEEKDAY(date, 2)`, `WEEKNUM`, `ISOWEEKNUM`, `TEXT(date, "yyyy-mm")` for month keys.
- [ ] **Building and shifting:** `DATE(y, m, d)`, `EDATE(start, months)`, `EOMONTH(start, months)`.
- [ ] **Working days:** `NETWORKDAYS(start, end, [holidays])`, `NETWORKDAYS.INTL`, `WORKDAY`.
- [ ] **Differences:** `DATEDIF(start, end, "Y"/"M"/"D")` for age or tenure; plain subtraction for days.
- [ ] **Dates stored as text:** imported text dates may not be real dates; convert with `DATEVALUE` or set the type in Power Query with the right locale.

### Day 10 · Must-dos (hands-on production tasks)

- [ ] Import [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv) into a Table and confirm `OrderDate`, `SLADueDate` and `ShippedDate` are real dates (`ISNUMBER`).
- [ ] Add columns: Month key `=TEXT([@OrderDate],"yyyy-mm")`, Weekday, and Days to ship `=IF([@ShippedDate]="","",[@ShippedDate]-[@OrderDate])`.
- [ ] Add an SLA flag: "On time" if shipped on or before `SLADueDate`, "Late" if shipped after, "Not shipped" if `ShippedDate` is blank, and "Late (open)" if not shipped and `SLADueDate` is before a fixed report date.
- [ ] Compute working days between order and shipment with `NETWORKDAYS`, with a small holiday list.
- [ ] On *Employee Records*, compute tenure in years with `DATEDIF`, and on *Order Info* compute days between `OrderDate` and `RequiredDate`.
- [ ] Build a month-end table: for each month in the Orders data, show start `=EOMONTH(date,-1)+1` and end `=EOMONTH(date,0)`, and count orders per month with `COUNTIFS` on date ranges.

### Day 10 · 🎯 Interview questions

- [ ] **How are dates stored in Excel?**
  <details><summary>Answer</summary>

  As serial numbers: whole days since 31 Dec 1899 (Excel's 1900 system treats 1900 as a leap year). Times are fractions, so 0.5 is noon. That's why subtracting two dates gives the number of days.
  </details>
- [ ] **How do you get the last day of the month for a date?**
  <details><summary>Answer</summary>

  `=EOMONTH(A2, 0)`. `EOMONTH(A2, 1)` gives the end of next month, and `EOMONTH(A2, -1)+1` gives the first day of the current month.
  </details>
- [ ] **How do you calculate business days between two dates, excluding holidays?**
  <details><summary>Answer</summary>

  `=NETWORKDAYS(start, end, holidays)`. Use `NETWORKDAYS.INTL` if weekends aren't Saturday and Sunday.
  </details>
- [ ] **Imported dates show as text or are swapped day/month. How do you fix this reliably?**
  <details><summary>Answer</summary>

  In Power Query, set the column type with "Using Locale" and pick the source's locale. In formulas, `DATEVALUE` depends on system settings; `DATE(year, month, day)` with extracted parts is safer. Check with `ISNUMBER`.
  </details>

### Day 10 · End-of-day check

Can you build a month key, compute an SLA status with blanks handled, and explain date serial numbers?

---
## Day 11: PivotTables: building, summarizing and grouping

**Phase 4 · PivotTables and visualization**

### Day 11 · Source material

- [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx): *ORDER DATA (PIVOTTABLE)* (table `PT_ORDER_DATA`: Order ID, Customer, Employee, Order Date, Shipped Date, Ship Via, Freight, Ship Country).
- [COMPLETED-Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel102ExtraPractice-01.xlsx): a PivotTable of Sum of Freight and Average of Freight by Ship Via.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *Sales Data* (2013–2015 ice cream sales) and *Order Info*.
- Extra data (dapz, optional): [NYCCollisions.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/NYCCollisions.xlsx) (238,421 collisions) and [PivotTable+Case+Studies.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Data%20Analysis%20with%20Excel%20Pivot%20Tables/PivotTable%2BCase%2BStudies.xlsx); see [Additional practice datasets](practice_datasets.md).
- Zip: `claide/Excel102ExtraPractice-01.xlsx`, `claide/Excel102Exercises.xlsx`.

### Day 11 · Specific concepts & formulas

- [ ] **PivotTable areas:** Filters, Columns, Rows, Values; drag fields to summarize.
- [ ] **Source choice:** build from a Table so new rows are included on refresh; check the source range if built from a plain range.
- [ ] **Summarize values by:** Sum, Count, Average, Max, Min, Distinct Count (Distinct Count needs "Add this data to the Data Model").
- [ ] **Show values as:** % of Grand Total, % of Row/Column Total, Difference From, Running Total, Rank.
- [ ] **Grouping:** group dates by Months, Quarters, Years; group numbers into bands.
- [ ] **Refresh:** PivotTables don't update automatically; use Refresh or Refresh All, and "Refresh data when opening the file".
- [ ] **Layout and design:** Compact, Outline and Tabular forms; Repeat All Item Labels; Grand Totals on/off.

### Day 11 · Must-dos (hands-on production tasks)

- [ ] Create a PivotTable from `PT_ORDER_DATA` showing total and average Freight by Ship Via, matching the COMPLETED workbook.
- [ ] Add Ship Country to Rows and Employee to Columns; switch to Tabular layout and repeat item labels.
- [ ] Group Order Date by Years and Months (and Quarters) and show Freight by month.
- [ ] Show Freight as % of Grand Total, then as a running total by month.
- [ ] Build a PivotTable from *Sales Data* in [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): Sales by Year and Region, with Type as a column field.
- [ ] Add rows to the source Table, refresh, and confirm the PivotTable includes them.
- [ ] Extra (dapz): from [NYCCollisions.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/NYCCollisions.xlsx) (*Data*, 238,421 rows), build a PivotTable of collision counts by `Borough`, group `Date` by Years and Months, and show counts as % of column total. Note how blank boroughs appear.

### Day 11 · 🎯 Interview questions

- [ ] **Why doesn't a PivotTable update when the source data changes?**
  <details><summary>Answer</summary>

  A PivotTable reads from a cached copy of the data. It updates only on Refresh (or Refresh All). Basing it on a Table also makes sure new rows are included in the source.
  </details>
- [ ] **How do you show values as a percentage of the total?**
  <details><summary>Answer</summary>

  Right-click the value field > Show Values As > % of Grand Total (or % of Column/Row Total, % of Parent Total).
  </details>
- [ ] **How do you count unique customers in a PivotTable?**
  <details><summary>Answer</summary>

  When creating the PivotTable, tick "Add this data to the Data Model", then set the value field to Distinct Count. Without the Data Model, Count counts rows, including repeats.
  </details>
- [ ] **Grouping dates fails with "Cannot group that selection". Why?**
  <details><summary>Answer</summary>

  Some cells in the date field are text dates or blank, so Excel doesn't see a pure date field. Fix the source (convert to real dates, fill or handle blanks), refresh, then group again.
  </details>

### Day 11 · End-of-day check

Can you build a PivotTable from a Table, group dates, show percentages, and explain why a refresh is needed?

---

## Day 12: PivotTable dashboards: slicers, timelines, calculated fields and PivotCharts

**Phase 4 · PivotTables and visualization**

### Day 12 · Source material

- [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx): *DASHBOARD PIVOTABLE* (areas marked "CHART HERE" and "DATE TIMELINE HERE").
- [COMPLETED-Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel102ExtraPractice-01.xlsx): dashboard with a slicer (`Slicer_Ship_Via`), a timeline (`NativeTimeline_Order_Date`) and a chart.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *Charting* (weekly sales by salesperson).
- [ManagingAndSummarizingLargeExcelDatasets-01.pdf](https://github.com/yash9614/xlr__/blob/main/ManagingAndSummarizingLargeExcelDatasets-01.pdf): filtering with Filters and Slicers, PivotCharts.
- Zip: `claide/COMPLETED-Excel102ExtraPractice-01.xlsx`.

### Day 12 · Specific concepts & formulas

- [ ] **Report Filter vs slicer:** the Filters area filters one PivotTable; slicers are visible buttons that can control several PivotTables (Report Connections).
- [ ] **Timeline:** a date slicer with Day, Month, Quarter and Year levels.
- [ ] **Calculated fields:** PivotTable Analyze > Fields, Items & Sets > Calculated Field, for example `= Freight / Orders`; they sum the underlying fields, so ratios can be wrong if built from averages.
- [ ] **Calculated items:** calculations between items of one field; they can break grouping and subtotals, so calculated fields or source columns are usually safer.
- [ ] **PivotCharts:** linked to the PivotTable; layout changes update the chart.
- [ ] **GETPIVOTDATA:** Excel writes `=GETPIVOTDATA(...)` when you reference a PivotTable cell; useful for stable dashboard KPIs, and can be turned off.
- [ ] **Dashboard layout:** KPIs at the top, slicers on the side, one or two charts, consistent colors, no clutter.

### Day 12 · Must-dos (hands-on production tasks)

- [ ] On *DASHBOARD PIVOTABLE*, rebuild the dashboard from the COMPLETED workbook: freight by Ship Country, a PivotChart, the Ship Via slicer and the Order Date timeline.
- [ ] Add a second PivotTable (for example orders by Employee) and connect the same slicer to both.
- [ ] Add a calculated field for average freight per order only if it is meaningful, and compare it with a proper Average summary to see the difference.
- [ ] Create KPI cells that read from the PivotTable with `GETPIVOTDATA`, and check they still work after sorting the PivotTable.
- [ ] Make a column chart from *Charting* in [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx) and apply a chart template.
- [ ] Extra (dapz): on [LAXFlights.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/LAXFlights.xlsx) (*Flights*, 4,985 rows), build a PivotTable of flights and average `Departure Delay` by `Airline`, add a PivotChart, and add slicers for `Airline` and `Cancelled`.

### Day 12 · 🎯 Interview questions

- [ ] **What is the difference between a slicer and a Report Filter?**
  <details><summary>Answer</summary>

  Both filter a PivotTable. A slicer shows the available values as buttons, makes the current filter visible, and can be connected to multiple PivotTables and PivotCharts, which makes it better for dashboards.
  </details>
- [ ] **What is a calculated field, and what is its limitation?**
  <details><summary>Answer</summary>

  A calculated field is a formula built from other PivotTable fields, such as `= Revenue - Cost`. It works on the SUM of each field, so formulas that need averages or row-level ratios can give wrong results. A calculated column in the source Table or a DAX measure is often more reliable.
  </details>
- [ ] **What does `GETPIVOTDATA` do?**
  <details><summary>Answer</summary>

  It returns a value from a PivotTable by field names and items, for example `=GETPIVOTDATA("Sum of Freight", $B$3, "Ship Via", "Speedy Express")`. It keeps pointing to the right value when the PivotTable layout changes.
  </details>
- [ ] **How do you let one slicer control several PivotTables?**
  <details><summary>Answer</summary>

  Right-click the slicer > Report Connections, then tick the PivotTables it should control. They must share the same source or cache (or Data Model relationship).
  </details>

### Day 12 · End-of-day check

Can you build a dashboard with a slicer connected to two PivotTables, a timeline and KPI cells using GETPIVOTDATA?

---

## Day 13: Charts that communicate, and presenting results

**Phase 4 · PivotTables and visualization**

### Day 13 · Source material

- [PresentingDataEffectivelywithExcelCharts-01.pdf](https://github.com/yash9614/xlr__/blob/main/PresentingDataEffectivelywithExcelCharts-01.pdf): creating, moving, modifying, filtering and printing charts; chart templates.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *Charting*, *2013*/*2014*/*2015* circulation results.
- [Excel101ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel101ExtraPractice-01.xlsx): *Column Chart*.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Transactions* (`tblTransactions`, 850 rows of 2025 sales).
- Zip: `claide/PresentingDataEffectivelywithExcelCharts-01.pdf`, `claide/Excel102Exercises.xlsx`.

### Day 13 · Specific concepts & formulas

- [ ] **Choosing a chart:** column/bar for categories, line for time, combo for two measures with different scales, scatter for relationships, histogram for distributions.
- [ ] **Chart data source:** Chart Design > Select Data; charts based on Tables expand with new data.
- [ ] **Dynamic chart ranges:** a chart fed by a spill range (`E2#`) or a PivotChart updates automatically.
- [ ] **Chart filters:** the funnel button at the top-right of a chart hides series or categories temporarily.
- [ ] **Combo charts and secondary axis:** use sparingly and label both axes.
- [ ] **Design principles:** clear title that states the message, sorted bars, minimal gridlines, consistent colors, direct data labels, no 3D.
- [ ] **Sparklines:** Insert > Sparklines for small in-cell trends.
- [ ] **Printing and export:** print chart only vs chart and worksheet; set print area, orientation and headers.

### Day 13 · Must-dos (hands-on production tasks)

- [ ] Build a PivotChart of monthly revenue from `tblTransactions` and format it with a clear title, data labels and no unnecessary gridlines.
- [ ] Create a combo chart: monthly revenue as columns and units sold as a line on a secondary axis.
- [ ] Build a sorted bar chart of revenue by sales rep (sort the PivotTable descending).
- [ ] Add sparklines showing each region's monthly revenue trend.
- [ ] Save one chart as a template and apply it to another chart.
- [ ] Set the print area and page setup for a one-page summary, and export it to PDF.

### Day 13 · 🎯 Interview questions

- [ ] **How do you make a chart update automatically when data is added?**
  <details><summary>Answer</summary>

  Base it on an Excel Table, a PivotTable/PivotChart, or a dynamic spill range. Fixed ranges don't expand.
  </details>
- [ ] **When is a secondary axis useful, and what is the risk?**
  <details><summary>Answer</summary>

  It helps show two measures with very different scales, like revenue and units. The risk is that readers misread which line belongs to which axis, so label both axes clearly and use it only when needed.
  </details>
- [ ] **How would you present a ranking of sales reps clearly?**
  <details><summary>Answer</summary>

  Use a horizontal bar chart sorted descending, with data labels and a title that states the insight. Avoid pie charts and 3D effects.
  </details>
- [ ] **What is the difference between a PivotChart and a normal chart?**
  <details><summary>Answer</summary>

  A PivotChart is linked to a PivotTable, so it follows the PivotTable's layout, grouping and filters, and has field buttons. A normal chart is linked directly to cell ranges.
  </details>

### Day 13 · End-of-day check

Can you pick the right chart for a question, build a combo chart, and explain how to keep charts updating automatically?

---

## Day 14: Formula auditing, protection and named ranges

**Phase 5 · Reliability: auditing, protection and what-if**

### Day 14 · Source material

- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Formula Auditing* (contains deliberate errors), *Worksheet Protection*, named ranges `CommSales` and `MonthlyGoal`, *Emp Commission*.
- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *CUSTOMER INFO* table and lookup sheets.
- Zip: `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`.

### Day 14 · Specific concepts & formulas

- [ ] **Auditing tools:** Trace Precedents, Trace Dependents, Show Formulas (`Ctrl+``), Error Checking, Evaluate Formula (step through a formula), Watch Window.
- [ ] **Common errors:** `#N/A`, `#VALUE!`, `#REF!`, `#DIV/0!`, `#NAME?`, `#SPILL!`, `#CALC!`; and silent errors like wrong ranges or inconsistent formulas.
- [ ] **Planted bugs on *Formula Auditing*:** `H6` checks `$I$3` and `H7` checks `$I$4` instead of the goal in `$I$2`; `I5` compares `H5="YES "` (trailing space); `H8` returns `"YES "` with a trailing space.
- [ ] **Named ranges:** define names (Formulas > Define Name / Name Manager), use them in formulas (`=C5*MonthlyGoal`), scope (workbook vs sheet).
- [ ] **Protection:** lock/unlock cells (Format Cells > Protection), then Review > Protect Sheet; allow selecting locked/unlocked cells; protect workbook structure.
- [ ] **Go To Special:** select formulas, constants, blanks, precedents or dependents.

### Day 14 · Must-dos (hands-on production tasks)

- [ ] On *Formula Auditing*, use Trace Precedents and Evaluate Formula to find every error, list them, and fix them so all four salespeople are judged against `$I$2` and the bonus logic works.
- [ ] Use Show Formulas to scan the sheet for inconsistent formulas, then turn it off.
- [ ] Use the named ranges `CommSales` and `MonthlyGoal` in a formula, and create your own named range for a tax or commission rate.
- [ ] On *Worksheet Protection*, unlock only the weekly input cells, protect the sheet, and test that formula cells can't be edited.
- [ ] Add a Watch Window entry for a key total and change inputs to see it update.

### Day 14 · 🎯 Interview questions

- [ ] **How do you audit a workbook someone else built?**
  <details><summary>Answer</summary>

  Show Formulas to scan for inconsistent formulas or hardcoded numbers, Trace Precedents/Dependents, Evaluate Formula for complex logic, Error Checking, and Go To Special to find constants inside formula ranges. Then reconcile outputs against source totals.
  </details>
- [ ] **Two cells look identical ("YES" and "YES") but a comparison returns FALSE. Why?**
  <details><summary>Answer</summary>

  One has a trailing or leading space, or a hidden character. Check with `LEN` or `EXACT`, and clean with `TRIM`. The *Formula Auditing* sheet has exactly this bug: `"YES "` with a trailing space.
  </details>
- [ ] **How do you protect formulas while letting users enter inputs?**
  <details><summary>Answer</summary>

  All cells are locked by default, but locking only applies after protection. Unlock the input cells, then Protect Sheet. Optionally hide formulas (Protection tab > Hidden) so they aren't visible in the formula bar.
  </details>
- [ ] **What are the advantages of named ranges?**
  <details><summary>Answer</summary>

  Formulas become readable (`=Sales*TaxRate`), names are absolute by default, and they can point to Tables or formulas. Keep names meaningful and check Name Manager for broken names (`#REF!`).
  </details>

### Day 14 · End-of-day check

Can you find the planted errors on the Formula Auditing sheet using auditing tools, and protect a sheet while leaving inputs editable?

---

## Day 15: Dynamic arrays: FILTER, UNIQUE, SORT, SORTBY, SEQUENCE and spill ranges

**Phase 6 · Dynamic arrays and modern formulas**

### Day 15 · Source material

- [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx): *FILTER FUNCTION*, *DYNAMIC FILTER* (customer selector), *CUSTOMER DATA* (`tblCustomerData`), *ORDER DATA* (`tblOrderData`).
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): "Dynamic Report" challenge with UNIQUE, FILTER and SORT.
- [README.md](https://github.com/yash9614/xlr__/blob/main/README.md): Phase 5, Dynamic Arrays.
- Zip: `claide/Excel365Functions-01.xlsx`, `claide/Orders_2025-1*.csv`.

### Day 15 · Specific concepts & formulas

- [ ] **Spilling:** a formula that returns several values spills into neighbouring cells; `#` refers to the whole spill range (`=SUM(E2#)`); `#SPILL!` means something blocks the spill.
- [ ] **FILTER:** `=FILTER(array, include, [if_empty])`; combine conditions with `*` (AND) and `+` (OR).
- [ ] **UNIQUE:** `=UNIQUE(array, [by_col], [exactly_once])`.
- [ ] **SORT / SORTBY:** `=SORT(array, [sort_index], [sort_order])`, `=SORTBY(array, by_array1, order1, ...)`.
- [ ] **SEQUENCE:** `=SEQUENCE(rows, [columns], [start], [step])` for numbered lists and calendars.
- [ ] **Dynamic drop-downs:** data validation lists based on `=UNIQUE(...)` spill ranges (`E2#`).
- [ ] **Helper functions:** `TAKE`, `DROP`, `CHOOSECOLS`, `HSTACK`, `VSTACK`, `XMATCH`.

### Day 15 · Must-dos (hands-on production tasks)

- [ ] On *FILTER FUNCTION*, list customers from one country with `=FILTER(tblCustomerData, tblCustomerData[Country]="Germany", "None")`.
- [ ] On *DYNAMIC FILTER*, make the customer selector drive a FILTER of `tblOrderData`, so changing the customer changes the spilled orders.
- [ ] Build the Dynamic Report from LEARNING_PATH: from the Orders CSVs, `=UNIQUE` for a region list, `=FILTER` for high-value orders, and `=SORT`/`SORTBY` on the result.
- [ ] Create a drop-down whose list comes from `=UNIQUE(...)`, so new regions appear automatically.
- [ ] Use `SEQUENCE` to number rows and `TAKE` to show the top 5 orders by value from a sorted FILTER result.
- [ ] Cause a `#SPILL!` error by typing in the spill range, then fix it.

### Day 15 · 🎯 Interview questions

- [ ] **What is a dynamic array formula?**
  <details><summary>Answer</summary>

  A formula that returns multiple values which spill automatically into neighbouring cells, without Ctrl+Shift+Enter. Examples are FILTER, UNIQUE, SORT, SEQUENCE and XLOOKUP returning a whole row.
  </details>
- [ ] **How do you combine AND and OR conditions in FILTER?**
  <details><summary>Answer</summary>

  Multiply conditions for AND and add them for OR: `=FILTER(data, (region="West")*(amount>1000))` and `=FILTER(data, (region="West")+(region="East"))`.
  </details>
- [ ] **What causes `#SPILL!`?**
  <details><summary>Answer</summary>

  Something blocks the spill range: a non-empty cell, a merged cell, the edge of the sheet, or a Table (spills can't go inside Tables). Clear or move the blocking cells.
  </details>
- [ ] **How do you get a distinct, sorted list of regions?**
  <details><summary>Answer</summary>

  `=SORT(UNIQUE(Orders[Region]))`.
  </details>

### Day 15 · End-of-day check

Can you build a FILTER report driven by a drop-down, explain `#`, and fix a `#SPILL!` error?

---
## Day 16: Power Query basics: importing text, CSV and Excel sources

**Phase 7 · Power Query ETL pipelines**

### Day 16 · Source material

- [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt): tab-delimited 2013 sales with `$2,395.50` style amounts and order numbers like `001`.
- Monthly files: [Jan2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Jan2015Sales.txt), [Feb2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Feb2015Sales.txt), [Mar2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Mar2015Sales.txt), [April2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/April2015Sales.txt), [May2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/May2015Sales.txt), [Nov2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Nov2015Sales.txt), [Dec2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Dec2015Sales.txt): tab-delimited, quoted amounts with spaces like `" 2,367.00 "`.
- [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv): 69 orders, 20 columns.
- [ManagingAndSummarizingLargeExcelDatasets-01.pdf](https://github.com/yash9614/xlr__/blob/main/ManagingAndSummarizingLargeExcelDatasets-01.pdf): Intro to Power Query and its sources.
- Zip: `claide/SalesData-TEXT-IMPORT.txt`, `claide/Orders_2025-10.csv`.

### Day 16 · Specific concepts & formulas

- [ ] **Get Data:** Data > Get Data > From File > From Text/CSV, From Excel Workbook, From Folder, From Database.
- [ ] **Power Query Editor:** preview, Applied Steps pane, Queries pane, formula bar with M code.
- [ ] **Core steps:** Promote Headers, Change Type (with locale), Remove Columns, Rename, Filter Rows, Remove Blank Rows.
- [ ] **Data types:** text, whole number, decimal, currency, date; type errors show as `Error` values.
- [ ] **Load options:** Close & Load to a Table, to a PivotTable, to the Data Model, or Connection Only.
- [ ] **Refresh:** right-click > Refresh, Data > Refresh All, and query properties (refresh on open, background refresh).
- [ ] **Why Power Query:** steps are recorded and repeatable, unlike manual copy-paste cleaning.

### Day 16 · Must-dos (hands-on production tasks)

- [ ] Import [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt) with Power Query; set Sales to a number (remove `$` and commas if needed) and keep `Order #` as text so `001` keeps its zeros.
- [ ] Import [Jan2015Sales.txt](https://github.com/yash9614/xlr__/blob/main/Jan2015Sales.txt); trim the ` Sales ` header and the spaces inside the quoted Sales values, then set the type.
- [ ] Import [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), check each column type, and load it as a Table named `tblOrdersOct`.
- [ ] Rename each query clearly (`qrySales2013`, `qryOrdersOct`) and review the Applied Steps.
- [ ] Change a value in a copy of the source file, refresh, and confirm the loaded table updates.

### Day 16 · 🎯 Interview questions

- [ ] **What is Power Query, and why use it instead of manual cleaning?**
  <details><summary>Answer</summary>

  Power Query (Get & Transform) is Excel's data import and transformation tool. It records each cleaning step, so when new data arrives you refresh instead of repeating the work by hand. It connects to files, folders, databases and web sources, and keeps the raw source unchanged.
  </details>
- [ ] **How do you keep leading zeros in IDs like `001` when importing?**
  <details><summary>Answer</summary>

  Set the column type to Text in Power Query before loading. If Excel converts it to a number, the zeros are lost.
  </details>
- [ ] **What is the difference between loading to a Table, a PivotTable report and the Data Model?**
  <details><summary>Answer</summary>

  A Table puts the rows on a worksheet. A PivotTable report loads straight into a PivotTable. The Data Model stores the data in the in-memory model for relationships and DAX, and can handle larger data without putting rows on sheets. "Connection Only" keeps the query without loading it.
  </details>
- [ ] **A type change shows errors in some rows. What do you do?**
  <details><summary>Answer</summary>

  Investigate first: filter to errors, check for text in numeric columns, different formats or locales. Fix with cleaning steps (replace values, trim, change type with locale) rather than just removing errors, and keep a count of rejected rows.
  </details>

### Day 16 · End-of-day check

Can you import a text file, fix types, explain the load options, and refresh after the source changes?

---

## Day 17: Power Query cleaning and transforming

**Phase 7 · Power Query ETL pipelines**

### Day 17 · Source material

- [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv): padded customer names (for example ` Canyon Group  `), Region values `E`, `C`, `W` and blanks, blank `ShippedDate` for New, Approved and Cancelled orders.
- [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx): regional records sheets (East, West, North, South) and *RECORDING*.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): *List Functions* (Division, Category, Jan, Feb, Mar: a wide layout to unpivot), *Employee Records*.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Contact List* (messy text).
- Zip: `claide/CleaningUpData.xlsx`, `claide/Orders_2025-12.csv`.

### Day 17 · Specific concepts & formulas

- [ ] **Text transforms:** Trim, Clean, Upper/Lower/Capitalize, Prefix/Suffix, Split Column (by delimiter or number of characters), Merge Columns, Extract.
- [ ] **Replace Values:** standardize codes like `E` → `East`; replace nulls.
- [ ] **Unpivot:** Unpivot Columns / Unpivot Other Columns turns wide month columns into Month and Value rows, the tidy shape PivotTables like.
- [ ] **Pivot Column:** the reverse, turning row values into columns.
- [ ] **Custom columns:** M expressions like `[Units] * [UnitPrice] * (1 - [DiscountRate])`, and conditional columns.
- [ ] **Duplicates and blanks:** Remove Duplicates on chosen columns; filter or fill blanks.
- [ ] **Group By:** aggregate in Power Query (sum, count, distinct count) before loading.

### Day 17 · Must-dos (hands-on production tasks)

- [ ] Load [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv) and trim `CustomerName`; check ` Summit  Enterprises    ` becomes `Summit Enterprises`.
- [ ] Standardize Region: replace `E`, `C`, `W` with East, Central, West, and decide how to label blank regions (for example "Unknown") without inventing data.
- [ ] Add a custom column `CalcTotal = [Units] * [UnitPrice] * (1 - [DiscountRate])` and compare it with `OrderTotal` to validate the source.
- [ ] Add conditional columns: `IsShipped`, and `SLAStatus` (Late if `ShippedDate` > `SLADueDate`).
- [ ] Unpivot *List Functions* in [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx) so Jan, Feb and Mar become rows with Month and Amount columns.
- [ ] Clean *Contact List* in Power Query with Trim, Clean and Capitalize, and compare with your Day 8 formula cleaning.

### Day 17 · 🎯 Interview questions

- [ ] **What is unpivoting, and why is it useful?**
  <details><summary>Answer</summary>

  Unpivoting turns columns (like Jan, Feb, Mar) into rows with an attribute column and a value column. Tidy, long data is easier to filter, group and summarize in PivotTables and the Data Model.
  </details>
- [ ] **How do you standardize inconsistent category values in Power Query?**
  <details><summary>Answer</summary>

  Trim and clean first, then use Replace Values for known variants, or merge with a mapping table that lists each variant and its standard value. A mapping table is easier to maintain and audit.
  </details>
- [ ] **Custom column vs conditional column?**
  <details><summary>Answer</summary>

  A conditional column builds if/then rules in a dialog without writing M. A custom column lets you write any M expression, including calculations across columns and functions.
  </details>
- [ ] **How do you handle missing values without hiding data problems?**
  <details><summary>Answer</summary>

  Understand why they are missing first. Keep meaningful blanks (for example unshipped orders), label unknown categories explicitly, and count missing values in a data-quality check instead of deleting rows silently.
  </details>

### Day 17 · End-of-day check

Can you trim, standardize, unpivot and add custom and conditional columns, and validate totals against the source?

---

## Day 18: Power Query append, merge, folder imports and refresh

**Phase 7 · Power Query ETL pipelines**

### Day 18 · Source material

- [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv): 69 + 66 + 61 = 196 orders covering October to December 2025.
- Monthly `*2015Sales.txt` files (Jan, Feb, Mar, April, May, Nov, Dec 2015).
- [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) and [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx) (*Customer Info*, *Order Info*) for merges.
- [NorthwindDB-IMPORT.zip](https://github.com/yash9614/xlr__/blob/main/NorthwindDB-IMPORT.zip): contains `NorthwindDB-IMPORT.accdb` (Categories, Customers, Employees, Order Details, Orders, Products, Shippers, Suppliers).
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): Power Query Append Challenge and Refresh Test.
- Extra data (dapz, optional): FoodMart transaction and lookup CSVs; see [Additional practice datasets](practice_datasets.md#1-foodmart-csv-files-star-schema).
- Zip: `claide/Orders_2025-*.csv`, `claide/NorthwindDB-IMPORT.zip`.

### Day 18 · Specific concepts & formulas

- [ ] **Append:** stack queries with the same columns on top of each other (`Table.Combine`); column names must match.
- [ ] **From Folder:** combine every file in a folder; new monthly files are picked up on refresh. Filter out temporary files and check the sample file.
- [ ] **Merge:** join two queries on key columns (`Table.NestedJoin`); join kinds: Left Outer, Right Outer, Full Outer, Inner, Left Anti, Right Anti.
- [ ] **Expand:** after a merge, expand only the needed columns from the nested table.
- [ ] **Anti joins:** Left Anti returns rows with no match, ideal for finding missing keys.
- [ ] **Refresh test:** edit a source file, refresh, and confirm results and dependent PivotTables update.
- [ ] **Database import:** Get Data > From Database > From Microsoft Access Database (Windows).

### Day 18 · Must-dos (hands-on production tasks)

- [ ] Do the Append Challenge: import the three Orders CSVs as separate queries, apply the same cleaning to each, append them into `qryOrdersAll`, add a Month column, load to a Table, and build a PivotTable.
- [ ] Put copies of the monthly `*2015Sales.txt` files in one folder and combine them with From Folder; add a new file and refresh to confirm it is included.
- [ ] Merge `qryOrdersAll` with `CustomerInfo` from [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) on Customer ID if the keys match; otherwise merge Orders with a customer list built from the Orders data and explain why.
- [ ] Use a Left Anti join to list customers with no orders (or orders with no matching customer).
- [ ] Do the Refresh Test: edit one source CSV (add a row, change a value), refresh the query and the PivotTable, and record the before/after totals.
- [ ] Optional: unzip [NorthwindDB-IMPORT.zip](https://github.com/yash9614/xlr__/blob/main/NorthwindDB-IMPORT.zip) and import the Orders and Customers tables from the Access database.
- [ ] Extra (dapz): put [FoodMart-Transactions-1997.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/FoodMart-Transactions-1997.csv) and [FoodMart-Transactions-1998.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/FoodMart-Transactions-1998.csv) in one folder and combine them with From Folder. Check the result has 86,837 + 182,883 = 269,720 rows and total `quantity` 833,489.
- [ ] Extra (dapz): merge the combined transactions with [Product-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Product-Lookup.csv) on `product_id` (Left Outer), expand `product_retail_price`, add `Revenue = [quantity] * [product_retail_price]`, and check total revenue is 1,764,546.44. Use a Left Anti join to confirm no transactions have an unmatched `product_id`.

### Day 18 · 🎯 Interview questions

- [ ] **What is the difference between append and merge in Power Query?**
  <details><summary>Answer</summary>

  Append stacks rows from two or more queries with similar columns (like monthly files). Merge joins columns from two queries side by side based on matching keys, like a SQL join.
  </details>
- [ ] **Which merge join kinds do you know?**
  <details><summary>Answer</summary>

  Left Outer (all from first, matches from second), Right Outer, Full Outer, Inner (only matches), Left Anti (rows in first with no match in second) and Right Anti.
  </details>
- [ ] **Why use From Folder instead of appending files one by one?**
  <details><summary>Answer</summary>

  From Folder combines all files in a folder with one query, so new files dropped into the folder are included on refresh without editing the query.
  </details>
- [ ] **After a merge, some rows show nulls in the new columns. What does that mean?**
  <details><summary>Answer</summary>

  Those rows had no match in the second query, often because of key mismatches: spaces, case, text vs number, or missing records. Check keys and use an anti join to list unmatched rows.
  </details>

### Day 18 · End-of-day check

Can you append monthly files, combine a folder, merge with the right join kind, and prove a refresh picks up changes?

---

## Day 19: Production Power Query: parameters, staging queries, data quality checks and M basics

**Phase 7 · Power Query ETL pipelines**

### Day 19 · Source material

- Your Day 16–18 queries on the Orders CSVs, monthly sales text files and [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx).
- [CustomersOrders-01.accdb](https://github.com/yash9614/xlr__/blob/main/CustomersOrders-01.accdb): Customers (91) and Orders (830).
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): "Document your Power Query steps (they are visible in the Applied Steps pane)."
- Zip: `claide/CustomersOrders-01.accdb`.

### Day 19 · Specific concepts & formulas

- [ ] **Staging queries:** connection-only queries that load and lightly clean each source; downstream queries reference them, so logic isn't duplicated.
- [ ] **Reference vs duplicate:** Reference points to another query's output; Duplicate copies its steps.
- [ ] **Parameters:** Manage Parameters for folder paths, date ranges or thresholds, so file locations can change without editing M.
- [ ] **Query folding:** Power Query pushes steps back to the source (databases); for files, folding doesn't apply, so filter early to reduce data.
- [ ] **M basics:** `let ... in`, `Table.SelectRows`, `Table.TransformColumns`, `Text.Trim`, `Text.Clean`, `each`.
- [ ] **Data quality checks:** a check query that counts rows, blanks, duplicates and unmatched keys, loaded to a Checks sheet.
- [ ] **Step naming and documentation:** rename steps, add descriptions in query properties.

### Day 19 · Must-dos (hands-on production tasks)

- [ ] Create a parameter `pFolderPath` for the folder holding the Orders CSVs and point the source steps to it.
- [ ] Turn each monthly Orders query into a staging query (connection only), and build `qryOrdersAll` by referencing them.
- [ ] Build a `qryDataQuality` check: row count per source file, count of blank Regions, count of blank ShippedDate by Status, count of duplicate OrderIDs, and the sum of OrderTotal.
- [ ] Load the checks to a *Checks* sheet and add a pass/fail flag comparing the loaded row count with 196.
- [ ] Open the Advanced Editor on one query and read the M code; rename two steps to meaningful names.
- [ ] Move the folder, update only the parameter, refresh, and confirm everything still works.

### Day 19 · 🎯 Interview questions

- [ ] **What is the difference between referencing and duplicating a query?**
  <details><summary>Answer</summary>

  A reference starts from the output of another query, so changes upstream flow through. A duplicate copies the steps, so later changes to the original don't affect it.
  </details>
- [ ] **Why use parameters in Power Query?**
  <details><summary>Answer</summary>

  They store values like folder paths, server names, dates or thresholds in one place. When a location or rule changes, you update the parameter instead of editing each query, which is important when files move between users or environments.
  </details>
- [ ] **What is query folding and why does it matter?**
  <details><summary>Answer</summary>

  Query folding is when Power Query translates steps into the source system's query language (for example SQL) so filtering and aggregation happen at the source. It matters for large database sources because it reduces data transfer and refresh time. Steps that can't fold are processed by Power Query itself.
  </details>
- [ ] **How do you make a refreshable report trustworthy?**
  <details><summary>Answer</summary>

  Keep raw sources unchanged, use staging queries, document steps, and add data-quality checks (row counts, totals, duplicates, unmatched keys) that are reviewed after every refresh.
  </details>

### Day 19 · End-of-day check

Can you explain staging queries, parameters and query folding, and build a data-quality check query?

---

## Day 20: What-if analysis: Goal Seek, Solver, Data Tables and Scenario Manager

**Phase 5 · Reliability: auditing, protection and what-if**

### Day 20 · Source material

- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Goal Seek* (mortgage 220,000 at 8% over 300 months), *Data Table* (`C7 = -PMT(C3/12,C4,C2)`, rates 7.25%–9%), *Solver* (plant shipping plan vs warehouse demands 180, 80, 190, 160), *Scenarios* (regional growth rates).
- [Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel103ExtraPractice-01.xlsx): *Single Data Table Practice* and *Multi Data Table* (compound interest with `FV`).
- [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx): completed data tables.
- Zip: `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`, `claide/Excel103ExtraPractice-01.xlsx`.

### Day 20 · Specific concepts & formulas

- [ ] **Goal Seek:** Data > What-If Analysis > Goal Seek: set one formula cell to a target by changing one input.
- [ ] **PMT and FV:** `=PMT(rate, nper, pv)` payment per period; `=FV(rate, nper, pmt, [pv])` future value.
- [ ] **One-variable data table:** one formula, a list of inputs in a column, Data Table with Column input cell.
- [ ] **Two-variable data table:** inputs across the top and down the side, formula in the top-left corner.
- [ ] **Solver:** set objective (min/max/value), variable cells, constraints, and solving method (Simplex LP for linear problems); enable via File > Options > Add-ins.
- [ ] **Scenario Manager:** save sets of input values (for example growth rates) and produce a summary report.
- [ ] **Performance note:** data tables recalculate many times; large ones can slow a workbook.

### Day 20 · Must-dos (hands-on production tasks)

- [ ] On *Goal Seek*, compute the current payment with `PMT`, then find the interest rate that makes the payment exactly 1,800.
- [ ] On *Data Table*, build the one-variable data table of payments for rates 7.25% to 9%.
- [ ] Complete *Single Data Table Practice* and *Multi Data Table* (investment vs years) and compare with the COMPLETED workbook.
- [ ] On *Solver*, choose which plants supply each quarter to meet warehouse demands at minimum shipping cost, with the plants' per-unit shipping costs, and read the Solver answer report.
- [ ] On *Scenarios*, create Base, Optimistic and Pessimistic scenarios for the regional growth rates and produce a Scenario Summary.
- [ ] Write three lines on how what-if tools support business decisions (pricing, loan terms, capacity planning).

### Day 20 · 🎯 Interview questions

- [ ] **What is the difference between Goal Seek and Solver?**
  <details><summary>Answer</summary>

  Goal Seek changes one input to make one formula reach a target. Solver changes several variable cells to minimize, maximize or reach a value, subject to constraints.
  </details>
- [ ] **How does a two-variable data table work?**
  <details><summary>Answer</summary>

  The formula goes in the top-left corner, one set of inputs goes across the top row and the other down the first column. Data Table then asks for the Row input cell and Column input cell, and fills the grid with results.
  </details>
- [ ] **When would you use Scenario Manager?**
  <details><summary>Answer</summary>

  To store and switch between named sets of inputs, such as base, best and worst case assumptions, and to summarize their effect on result cells in one report.
  </details>
- [ ] **Why can data tables slow down a workbook?**
  <details><summary>Answer</summary>

  Each cell in a data table recalculates the model with different inputs, so large tables multiply calculation work. Use fewer inputs, or set calculation to automatic except data tables.
  </details>

### Day 20 · End-of-day check

Can you use Goal Seek, build both kinds of data table, set up a Solver model with constraints, and summarize scenarios?

---
## Day 21: Power Pivot, the Data Model and basic DAX (plus VBA and Python awareness)

**Phase 8 · Data Model and DAX**

### Day 21 · Source material

- [CustomersOrders-01.accdb](https://github.com/yash9614/xlr__/blob/main/CustomersOrders-01.accdb): Customers (91 rows) and Orders (830 rows).
- [NorthwindDB-IMPORT.zip](https://github.com/yash9614/xlr__/blob/main/NorthwindDB-IMPORT.zip): `NorthwindDB-IMPORT.accdb` with Categories, Customers, Employees, Order Details, Orders, Products, Shippers, Suppliers.
- [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx): `CustomerInfo` and `OrderInfo` Tables.
- [README.md](https://github.com/yash9614/xlr__/blob/main/README.md): Phase 6, Power Pivot + basic DAX.
- VBA (secondary): [ExcelMacrosAndVBA-PP.pptx](https://github.com/yash9614/xlr__/blob/main/ExcelMacrosAndVBA-PP.pptx), [COM-QuarterlyReport-01.xlsm](https://github.com/yash9614/xlr__/blob/main/COM-QuarterlyReport-01.xlsm), [COM-QuarterlyReportForm-01.xlsm](https://github.com/yash9614/xlr__/blob/main/COM-QuarterlyReportForm-01.xlsm), [AddSheetError-Solution-01.txt](https://github.com/yash9614/xlr__/blob/main/AddSheetError-Solution-01.txt).
- Python (optional): [Excel-103-Python-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Python-01.xlsx) (table `tblSales`).
- Extension (dapz): [FoodMart CSV files](practice_datasets.md#1-foodmart-csv-files-star-schema) and the reference workbook [FoodMart-Data-Model-COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/FoodMart-Data-Model-COMPLETE.xlsx); see [Day 21 · FoodMart Power Pivot and DAX extension](#day-21--foodmart-power-pivot-and-dax-extension).
- Zip: `claide/CustomersOrders-01.accdb`, `claide/NorthwindDB-IMPORT.zip`, `claide/COM-QuarterlyReport-01.xlsm`.

### Day 21 · Specific concepts & formulas

- [ ] **Data Model:** an in-memory relational model (Power Pivot / VertiPaq) holding several tables; load with "Add this data to the Data Model".
- [ ] **Relationships:** one-to-many links on key columns (Customers[Customer ID] → Orders[CustomerID]); the "one" side must have unique keys.
- [ ] **Star schema:** fact tables (transactions) surrounded by dimension tables (customers, products, dates); filter from dimension to fact.
- [ ] **Measures vs calculated columns:** measures are calculated at query time in the PivotTable context; calculated columns are stored per row.
- [ ] **Basic DAX:** `Total Freight := SUM(Orders[Freight])`, `Orders Count := COUNTROWS(Orders)`, `Unique Customers := DISTINCTCOUNT(Orders[CustomerID])`.
- [ ] **CALCULATE:** `West Freight := CALCULATE([Total Freight], Customers[Region] = "West")` changes the filter context.
- [ ] **Date table:** a calendar table marked as a date table enables time intelligence like `TOTALYTD`.
- [ ] **VBA awareness:** macros record actions as VBA in modules; procedures, variables, loops, UserForms and error handling (`On Error GoTo`). Prefer Power Query for repeatable cleaning.
- [ ] **Python in Excel awareness:** `=PY()` cells run Python inside Excel (Microsoft 365, where available).

### Day 21 · Must-dos (hands-on production tasks)

- [ ] Load `CustomerInfo` and `OrderInfo` (or the Access Customers and Orders tables) to the Data Model with Power Query as connection only.
- [ ] Create the relationship Customers → Orders on Customer ID and check it in Diagram View.
- [ ] Build a PivotTable from the Data Model: Freight by Country and by Contact Title, using fields from both tables.
- [ ] Create measures `Total Freight`, `Order Count`, `Unique Customers` and `Avg Freight per Order := DIVIDE([Total Freight], [Order Count])`.
- [ ] Create a measure with `CALCULATE` for one country or shipper, and a `% of Total` measure using `ALL`.
- [ ] Optional: open [COM-QuarterlyReport-01.xlsm](https://github.com/yash9614/xlr__/blob/main/COM-QuarterlyReport-01.xlsm) in the VBA editor, read `LoopYearlyReport`, and describe what it automates and how Power Query could do the same.
- [ ] Optional: open [Excel-103-Python-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Python-01.xlsx) and note what a Python analysis of `tblSales` would add.

### Day 21 · 🎯 Interview questions

- [ ] **What is the Data Model, and when do you need it?**
  <details><summary>Answer</summary>

  The Data Model is Excel's in-memory relational engine. You need it to analyze several related tables without VLOOKUPs, to use Distinct Count in PivotTables, to write DAX measures, and to work with larger data than is comfortable on sheets.
  </details>
- [ ] **What is the difference between a measure and a calculated column in DAX?**
  <details><summary>Answer</summary>

  A calculated column is computed row by row and stored in the table. A measure is computed when used, based on the current filter context (the PivotTable row, column and slicer filters). Aggregations shown in PivotTables should usually be measures.
  </details>
- [ ] **What does `CALCULATE` do?**
  <details><summary>Answer</summary>

  It evaluates an expression in a modified filter context, for example `CALCULATE([Total Freight], Orders[ShipCountry] = "France")` computes total freight for France regardless of other filters on that column, unless kept by other rules.
  </details>
- [ ] **Why must the lookup side of a relationship have unique keys?**
  <details><summary>Answer</summary>

  Relationships are one-to-many: one customer can have many orders, but each customer ID must appear once in the customer table. Duplicates on the one side prevent the relationship or cause wrong totals.
  </details>
- [ ] **When would you still use VBA instead of Power Query?**
  <details><summary>Answer</summary>

  For automating workbook actions Power Query can't do: formatting, buttons, UserForms, exporting PDFs, or controlling workflow. For importing, cleaning and combining data, Power Query is usually simpler, refreshable and easier to audit.
  </details>

### Day 21 · FoodMart Power Pivot and DAX extension

A light extension using the FoodMart star schema from dapz ([Additional practice datasets](practice_datasets.md#1-foodmart-csv-files-star-schema)). It reuses the same ideas as the Customers/Orders model above on a larger, multi-table model. It is not a Power BI course: the goal is a handful of correct measures.

**The model**

| Role | Table (Power Query query name) | Source file | Key columns used |
| --- | --- | --- | --- |
| Fact | `Transactions` (1997 and 1998 appended, 269,720 rows) | FoodMart-Transactions-1997.csv, FoodMart-Transactions-1998.csv | `transaction_date`, `product_id`, `customer_id`, `store_id`, `quantity` |
| Dimension | `Product_Lookup` (1,560 rows) | Product-Lookup.csv | `product_id`, `product_brand`, `product_name`, `product_retail_price`, `product_cost` |
| Dimension | `Customer_Lookup` (10,281 rows) | Customer-Lookup.csv | `customer_id`, `customer_country`, `member_card` |
| Dimension | `Store_Lookup` (24 rows) | Store-Lookup.csv | `store_id`, `region_id`, `store_type`, `store_country` |
| Dimension (via Store) | `Region_Lookup` (109 rows) | Region-Lookup.csv | `region_id`, `sales_district`, `sales_region` |
| Dimension | `Calendar_Lookup` (730 rows, one `date` column) | Calendar-Lookup.csv | `date` |

**Relationships** (one-to-many, filter flows from the dimension to the fact):

- `Product_Lookup[product_id]` → `Transactions[product_id]`
- `Customer_Lookup[customer_id]` → `Transactions[customer_id]`
- `Store_Lookup[store_id]` → `Transactions[store_id]`
- `Region_Lookup[region_id]` → `Store_Lookup[region_id]`
- `Calendar_Lookup[date]` → `Transactions[transaction_date]`

```mermaid
flowchart LR
    P["Product_Lookup<br/>product_id"] --> T["Transactions (fact)<br/>transaction_date, product_id,<br/>customer_id, store_id, quantity"]
    C["Customer_Lookup<br/>customer_id"] --> T
    S["Store_Lookup<br/>store_id, region_id"] --> T
    R["Region_Lookup<br/>region_id"] --> S
    D["Calendar_Lookup<br/>date"] --> T
```

The transactions have no price column, so revenue comes from the product lookup. Add calculated columns on `Transactions`:

```
Revenue = Transactions[quantity] * RELATED(Product_Lookup[product_retail_price])
Cost = Transactions[quantity] * RELATED(Product_Lookup[product_cost])
```

**Measures** (create them on `Transactions`):

| Measure | DAX | Expected total (no filters) |
| --- | --- | --- |
| Total Quantity | `Total Quantity := SUM(Transactions[quantity])` | 833,489 |
| Transaction Lines | `Transaction Lines := COUNTROWS(Transactions)` | 269,720 |
| Unique Customers | `Unique Customers := DISTINCTCOUNT(Transactions[customer_id])` | 8,842 |
| Total Revenue | `Total Revenue := SUM(Transactions[Revenue])` | 1,764,546.44 |
| Total Cost | `Total Cost := SUM(Transactions[Cost])` | 711,727.66 |
| Profit | `Profit := [Total Revenue] - [Total Cost]` | 1,052,818.78 |
| Profit Margin | `Profit Margin := DIVIDE([Profit], [Total Revenue])` | 59.7% |
| Revenue per Customer | `Revenue per Customer := DIVIDE([Total Revenue], [Unique Customers])` | 199.56 |

**CALCULATE with a filter:**

```
USA Revenue := CALCULATE([Total Revenue], Store_Lookup[store_country] = "USA")
USA Revenue % := DIVIDE([USA Revenue], [Total Revenue])
Revenue 1998 := CALCULATE([Total Revenue], Calendar_Lookup[Year] = 1998)
```

Expected: USA Revenue 1,177,956.44 (66.8% of total); Revenue 1998 1,199,308.31. `Calendar_Lookup[Year]` is a column you add yourself (see the must-dos). `Store_Lookup[store_country]` filters `Transactions` because filters flow from the store dimension to the fact table.

Must-dos:

- [ ] Load the FoodMart CSVs with Power Query (From Folder for the two transaction files, as on Day 18) to the Data Model as connection only, and rename the queries to the table names above.
- [ ] Create the five relationships listed above and check them in Diagram View. Confirm the key columns on each lookup side have no duplicates.
- [ ] Add the calculated columns `Revenue` and `Cost`, then create the measures `Total Quantity`, `Unique Customers`, `Total Revenue`, `Profit` and `Profit Margin`. Check the totals against the expected values.
- [ ] Build a PivotTable from the Data Model with `Store_Lookup[store_country]` or `Region_Lookup[sales_region]` on Rows and `Total Revenue`, `Unique Customers` and `USA Revenue %` as values. Add `Calendar_Lookup[date]` grouped by year, or add `Year` and `Month Name` columns to `Calendar_Lookup` in Power Query first.

Extra interview questions:

- [ ] **In the FoodMart model, why use relationships and measures instead of merging everything into one flat table?**
  <details><summary>Model answer</summary>

  A flat table repeats product, customer and store attributes on all 269,720 transaction rows, which makes the file bigger and harder to maintain. Relationships keep each dimension once, let one dimension (such as `Calendar_Lookup`) filter the fact table, and let measures like `Total Revenue` or `Unique Customers` be written once and reused in any PivotTable layout. Merging is still useful in Power Query when you need a flat extract or a calculated column.
  </details>
- [ ] **Why is `DIVIDE` preferred over the `/` operator in a measure like profit margin?**
  <details><summary>Model answer</summary>

  `DIVIDE([Profit], [Total Revenue])` returns blank (or an optional alternate result) when the denominator is zero or blank, instead of a `#DIV/0!` error. In a PivotTable, some filter combinations can have no revenue, so `DIVIDE` keeps the report clean.
  </details>
- [ ] **How can `Region_Lookup[sales_region]` filter `Transactions` if the two tables are not directly related?**
  <details><summary>Model answer</summary>

  Through `Store_Lookup`: `Region_Lookup[region_id]` → `Store_Lookup[region_id]` and `Store_Lookup[store_id]` → `Transactions[store_id]`. Filters flow from the one side to the many side along the chain, so a region filter limits stores, which limits transactions. This chain is why the layout is called a snowflake.
  </details>

### Day 21 · End-of-day check

Can you build a two-table Data Model, write SUM, DISTINCTCOUNT and CALCULATE measures, and explain measures vs calculated columns?

---

## Day 22: Production workbook architecture and advanced formulas (LET, LAMBDA)

**Phase 9 · Production dashboards, auditing, performance and governance**

### Day 22 · Source material

- Your cleaned outputs from Days 16–19 (combined Orders) and the Data Model from Day 21.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Transactions* and *Transaction Summary*.
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): "Always work with Excel Tables when possible. Prefer Power Query for any repeated cleaning."
- Zip: `claide/Orders_2025-*.csv`, `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`.

### Day 22 · Specific concepts & formulas

- [ ] **Layered architecture:** Raw (imported, untouched) → Staging (cleaned queries) → Calc (measures, PivotTables, formula models) → Output (dashboard/report) → Checks (reconciliation). Plus a Documentation sheet.
- [ ] **Separation rules:** inputs in clearly marked cells, no hardcoded numbers inside formulas, outputs never typed over.
- [ ] **LET:** `=LET(revenue, tbl[Revenue], cost, tbl[Cost], revenue - cost)` names intermediate results, improves readability and avoids repeating calculations.
- [ ] **LAMBDA:** `=LAMBDA(x, y, x*y)` defines custom functions; save them in Name Manager, for example `Margin = LAMBDA(rev, cost, (rev-cost)/rev)`.
- [ ] **LAMBDA helpers:** `MAP`, `BYROW`, `BYCOL`, `SCAN`, `REDUCE` apply logic across arrays.
- [ ] **Dynamic report formulas:** `GROUPBY` and `PIVOTBY` (newer Microsoft 365) summarize like PivotTables with formulas.
- [ ] **Documentation sheet:** purpose, sources, refresh steps, owner, change log.

### Day 22 · Must-dos (hands-on production tasks)

- [ ] Create a new workbook `Production_Orders_Report.xlsx` with sheets *Raw_Orders*, *Staging* (query outputs or connections), *Calc*, *Dashboard*, *Checks* and *Documentation*.
- [ ] Load the combined Orders data from your Day 18 query; keep the raw CSVs unchanged in `raw/`.
- [ ] Write a `LET` formula that computes margin per order from revenue and cost columns, and compare it with a plain formula.
- [ ] Create a named LAMBDA `Margin` and use it in the Calc sheet.
- [ ] Fill the *Documentation* sheet: sources, refresh steps, assumptions (for example how blank regions are labelled) and a change log.
- [ ] Draw the data flow (Raw → Staging → Calc → Output, with Checks) on the Documentation sheet using shapes or SmartArt.

### Day 22 · 🎯 Interview questions

- [ ] **How would you structure a production Excel workbook?**
  <details><summary>Answer</summary>

  Separate layers: raw inputs, staging/cleaning (often Power Query), calculations and models, outputs/dashboards, and checks/reconciliation, plus documentation. Each layer has one job, which makes the workbook easier to refresh, audit and hand over.
  </details>
- [ ] **What does `LET` do, and why use it?**
  <details><summary>Answer</summary>

  `LET` assigns names to values or calculations inside a formula and returns a final expression. It makes formulas readable, avoids repeating the same calculation, and can improve performance when an expensive expression is reused.
  </details>
- [ ] **What is `LAMBDA` used for?**
  <details><summary>Answer</summary>

  `LAMBDA` creates reusable custom functions without VBA. You define it once, save it with a name in Name Manager, and call it like any function, which keeps business rules consistent across the workbook.
  </details>
- [ ] **Why avoid hardcoded values inside formulas?**
  <details><summary>Answer</summary>

  Hidden constants are easy to miss and hard to update. Put assumptions like tax rates or targets in labelled input cells or named ranges so they are visible, documented and changed in one place.
  </details>

### Day 22 · End-of-day check

Can you describe each workbook layer, write a LET formula, and create and use a named LAMBDA?

---

## Day 23: Capstone: end-to-end production orders report

**Phase 9 · Production dashboards, auditing, performance and governance**

### Day 23 · Source material

- [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv).
- [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) (optional lookup table).
- Your Day 22 workbook `Production_Orders_Report.xlsx`.
- [LEARNING_PATH.md](https://github.com/yash9614/xlr__/blob/main/LEARNING_PATH.md): Append Challenge, Dynamic Report, Lookup Practice, Refresh Test.
- Zip: `claide/Orders_2025-*.csv`.

### Day 23 · Specific concepts & formulas

- [ ] **Pipeline:** parameter → folder/CSV sources → staging queries → cleaned appended table → Data Model or Table → PivotTables/measures → dashboard.
- [ ] **KPI definitions:** total revenue, order count, average order value, on-time SLA %, cancellation rate; write each definition down.
- [ ] **SLA logic:** compare `ShippedDate` with `SLADueDate`; handle unshipped orders separately.
- [ ] **Reconciliation:** dashboard totals must equal source totals (sum of `OrderTotal` = 46,663.38 across the 196 orders, unless cancelled orders are excluded by a documented rule).
- [ ] **Interactivity:** slicers for Region, Status and Month; dynamic FILTER lists for details.
- [ ] **Refresh process:** documented steps to add a new month and refresh.

### Day 23 · Must-dos (hands-on production tasks)

- [ ] Build the full pipeline in `Production_Orders_Report.xlsx`: import and clean the three Orders CSVs with Power Query (trim names, standardize regions, set types), append, and load to a Table and/or the Data Model.
- [ ] Create KPIs: total revenue, orders, average order value, on-time delivery %, delayed %, cancelled %.
- [ ] Build a dashboard with revenue by Region and by Month, status breakdown, top customers, and slicers for Region, Status and Month.
- [ ] Add a details section using `FILTER`/`SORTBY` driven by a drop-down (for example orders for a selected customer).
- [ ] Fill the *Checks* sheet: row counts per file (69, 66, 61; total 196), duplicate OrderIDs (0), revenue total vs source, and unmatched lookups.
- [ ] Refresh test: add a copy of one CSV with a few changed rows as a "new month" or edit a value, refresh all, and confirm KPIs, dashboard and checks update.
- [ ] Update the Documentation sheet with KPI definitions and refresh steps.

### Day 23 · 🎯 Interview questions

- [ ] **Walk me through a report you built from raw files to dashboard.**
  <details><summary>Answer</summary>

  Use a clear structure: sources (three monthly Orders CSVs), Power Query cleaning (trim, standardize, types), append, load to Table/Data Model, measures and PivotTables, dashboard with slicers, reconciliation checks, and refresh process. Mention decisions like how blank regions and unshipped orders were handled.
  </details>
- [ ] **How do you define and calculate on-time delivery rate?**
  <details><summary>Answer</summary>

  On-time shipped orders divided by shipped orders: `ShippedDate <= SLADueDate`. State how unshipped and cancelled orders are treated, and keep the definition on the Documentation sheet.
  </details>
- [ ] **How do you prove the dashboard numbers are correct?**
  <details><summary>Answer</summary>

  Reconcile: compare row counts and revenue totals with the source files, check duplicates and missing keys, and compare KPI values computed a second way (for example SUMIFS vs PivotTable vs DAX).
  </details>
- [ ] **A new month's file arrives. What happens in your workbook?**
  <details><summary>Answer</summary>

  If the query reads from a folder, drop the file in and Refresh All. Otherwise update the parameter or add the file query. Then review the Checks sheet before sharing.
  </details>

### Day 23 · End-of-day check

Does your capstone refresh end to end, do the checks reconcile to the source, and can you explain every KPI definition?

---

## Day 24: Auditing, performance tuning, governance and version hygiene

**Phase 9 · Production dashboards, auditing, performance and governance**

### Day 24 · Source material

- Your capstone workbook from Day 23.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Formula Auditing*, *Worksheet Protection*.
- [COMPLETED-Excel103ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/COMPLETED-Excel103ExtraPractice-01.xlsx): *VLOOKUP FUNCTION Practice* uses `OFFSET` inside `MATCH`, an example of a volatile function.
- VBA files for macro security awareness: [COM-IntroToExcelVBACode-01.xlsm](https://github.com/yash9614/xlr__/blob/main/COM-IntroToExcelVBACode-01.xlsm), [AddSheetError-Solution-01.txt](https://github.com/yash9614/xlr__/blob/main/AddSheetError-Solution-01.txt).
- Zip: `claide/COMPLETED-Excel103ExtraPractice-01.xlsx`.

### Day 24 · Specific concepts & formulas

- [ ] **Audit checklist:** inputs vs formulas, consistent formulas across rows, broken names and links (`#REF!`), external links, hidden sheets, hardcoded numbers.
- [ ] **Reconciliation sheet:** source totals vs report totals, row counts, duplicate counts, error counts, with pass/fail flags.
- [ ] **Volatile functions:** `OFFSET`, `INDIRECT`, `TODAY`, `NOW`, `RAND`, `RANDBETWEEN` recalculate often; replace `OFFSET`/`INDIRECT` with structured references, `INDEX` or Tables where possible.
- [ ] **Performance:** avoid whole-column references in heavy formulas, limit conditional formatting ranges, avoid excessive data tables, use Power Query/Data Model for large data, check calculation mode.
- [ ] **Workbook size:** unused formatted ranges, excessive styles, leftover Pivot caches.
- [ ] **Governance:** protection, input validation, documentation, access to sensitive data, macro security settings (don't enable macros from unknown sources).
- [ ] **Version hygiene:** clear file names with version or date suffix, change log, no duplicate "(1)" copies without purpose, store raw data separately, keep a backup before major changes.

### Day 24 · Must-dos (hands-on production tasks)

- [ ] Audit your capstone with Show Formulas, Trace Precedents, Error Checking and Name Manager; list every issue found and fix it.
- [ ] Complete the *Checks* sheet with pass/fail flags for row counts, revenue totals, duplicates, blanks and errors.
- [ ] Find volatile functions in your workbooks (including the `OFFSET` in the COMPLETED 103 VLOOKUP sheet) and replace at least one with a non-volatile alternative, for example `INDEX` or `XLOOKUP`.
- [ ] Check calculation time and file size before and after performance fixes (Formulas > Calculation Options; file properties).
- [ ] Protect formula and output sheets, leaving only input cells unlocked.
- [ ] Apply version hygiene: save `Production_Orders_Report_v1.xlsx`, add a change log entry, and remove or archive unnecessary duplicates in your practice folder (not in the repo).
- [ ] Review macro security: note how Excel handles macros in `.xlsm` files and why unknown macros shouldn't be enabled.

### Day 24 · 🎯 Interview questions

- [ ] **Which functions are volatile, and why do they matter?**
  <details><summary>Answer</summary>

  `OFFSET`, `INDIRECT`, `TODAY`, `NOW`, `RAND`, `RANDBETWEEN` and a few others recalculate whenever Excel recalculates, even if their inputs didn't change. Many of them across large ranges can slow a workbook, so replace them with structured references or `INDEX` where possible.
  </details>
- [ ] **How do you make a slow workbook faster?**
  <details><summary>Answer</summary>

  Reduce volatile functions, avoid whole-column references in complex formulas, limit conditional formatting and data validation ranges, move heavy cleaning to Power Query, use the Data Model for large data, remove unused ranges and styles, and consider manual calculation while editing.
  </details>
- [ ] **How do you hand over a workbook to another analyst safely?**
  <details><summary>Answer</summary>

  Provide documentation (sources, refresh steps, KPI definitions), a Checks sheet, protected formula sheets, clear input areas, a change log, and a clean versioned file name. Remove external links and sensitive data that aren't needed.
  </details>
- [ ] **What checks would you run before sending a monthly report?**
  <details><summary>Answer</summary>

  Refresh all, confirm row counts match sources, reconcile totals, check duplicates and blanks, look for error values, check slicers and dates cover the right period, and confirm the version and change log are updated.
  </details>

### Day 24 · End-of-day check

Can you audit a workbook systematically, name the volatile functions, and list the checks to run before sending a report?

---

## Day 25: Timed Excel case study and full mock interview

**Phase 10 · Capstone review and interview mastery**

### Day 25 · Source material

- Your capstone workbook and Checks sheet from Days 23–24.
- [README.md](https://github.com/yash9614/xlr__/blob/main/README.md): Quick Interview Prep Checklist.
- [Excel-103-Advanced-ExerciseFile-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel-103-Advanced-ExerciseFile-01.xlsx): *Transactions* (`tblTransactions`) as a fresh case-study dataset.
- Monthly `*2015Sales.txt` files as a second unseen source.
- Zip: `claide/Excel-103-Advanced-ExerciseFile-01.xlsx`, `claide/*2015Sales.txt`.

### Day 25 · Specific concepts & formulas

- [ ] **Case-study approach:** understand the question, inspect and profile the data, clean (Power Query), model (Tables/Data Model), analyze (PivotTables, formulas), visualize, check, and explain.
- [ ] **Time management:** split a timed case into inspect, clean, analyze, present and check.
- [ ] **Explaining trade-offs:** formula vs PivotTable vs Power Query vs DAX, and why you chose one.
- [ ] **Interview checklist from README:** XLOOKUP vs VLOOKUP, SUMIFS with multiple conditions, PivotTable with grouping and slicer, clean and append CSVs with Power Query and refresh, FILTER + UNIQUE dynamic list, Table with structured references.
- [ ] **Storytelling:** state the business question, the answer, the evidence and the caveats.
- [ ] **Review gaps:** list weak topics and plan the next practice cycle.

### Day 25 · Must-dos (hands-on production tasks)

- [ ] **Timed case (60–75 min):** using `tblTransactions`, answer: Which region and sales rep drive revenue? How does revenue trend by month? Which products are top 5? Build a cleaned Table, a PivotTable dashboard with slicers, and a Checks sheet, then write a 5-line summary of findings.
- [ ] **Second timed drill (30 min):** combine the monthly `*2015Sales.txt` files with From Folder, clean the Sales column, and summarize sales by Month and Region.
- [ ] **Mock interview (30–40 min):** answer all interview questions you marked as weak during Days 1–24 out loud, plus "walk me through your capstone".
- [ ] Complete the README Quick Interview Prep Checklist and tick each item.
- [ ] Review the progress table, list remaining gaps, and write a Week 2+ plan (for example deeper DAX, Power BI, or more case studies).
- [ ] Answer the [scenario interview prompts](#scenario-interview-prompts-choosing-the-right-tool) out loud before revealing each model answer.
- [ ] Sign off your capstone with the one-page [Production Workbook Checklist](production_workbook_checklist.md).

### Day 25 · 🎯 Interview questions

- [ ] **How do you approach an unfamiliar dataset in Excel?**
  <details><summary>Answer</summary>

  Profile it first: size, columns, types, blanks, duplicates, ranges and outliers. Then clean in a repeatable way (Power Query), convert to Tables, analyze with PivotTables or formulas, visualize, and reconcile results with the raw data before presenting.
  </details>
- [ ] **When would you use a formula, a PivotTable, Power Query or DAX?**
  <details><summary>Answer</summary>

  Formulas for row-level calculations and small dynamic reports; PivotTables for quick interactive summaries; Power Query for repeatable import, cleaning and combining; DAX and the Data Model for measures across related tables and larger data.
  </details>
- [ ] **Tell me about a time you found an error in a report. How did you handle it?**
  <details><summary>Answer</summary>

  Structure with STAR: the situation, the check that found the error (for example reconciliation), the root cause (such as a lookup mismatch or wrong range), the fix, and the prevention (checks sheet, documentation). Use a real example from your practice, such as the planted errors on the Formula Auditing sheet or the Top Sales Rep formula.
  </details>
- [ ] **How do you make sure a monthly report is delivered accurately and on time?**
  <details><summary>Answer</summary>

  Automate imports with Power Query, keep a documented refresh process, run reconciliation checks after each refresh, use templates and consistent layouts, and keep versioned files with a change log.
  </details>

### Day 25 · End-of-day check

Can you complete a timed case from raw data to checked dashboard, and explain your choices clearly in a mock interview?

---
## Scenario Interview Prompts: Choosing the Right Tool

Short scenarios where the interviewer wants to hear **which tool** you would use (Power Query, dynamic arrays, PivotTables, or Power Pivot/DAX) and **why**. Answer out loud first, then open the model answer. These 8 prompts are counted in the progress table.

- [ ] **1. Every month a new CSV of orders lands in a shared folder. You clean the same columns each time and rebuild a summary. Which tool, and how do you set it up?**
  <details><summary>Model answer</summary>

  **Power Query**, with **From Folder** and a folder-path parameter. The cleaning steps are recorded once and re-run on refresh, and next month's file is picked up automatically. Load to a Table or the Data Model and put a PivotTable on top for the summary. Dynamic arrays or manual formulas would need the ranges and cleaning redone or carefully extended each month. A PivotTable alone doesn't clean or combine files.
  </details>
- [ ] **2. A manager wants to slice revenue by region and month, change the layout by dragging fields, and see a chart, in a meeting, without writing formulas.**
  <details><summary>Model answer</summary>

  **PivotTable** with a PivotChart and slicers. It is built for interactive summaries and regrouping. A dynamic-array report with `GROUPBY`/`PIVOTBY` or `SUMIFS` can do it too, and wins when the layout must be fixed and formula-driven, or when the report must recalculate without a refresh. Power Query is only needed first if the data must be cleaned or combined.
  </details>
- [ ] **3. On a dashboard sheet, a drop-down picks a region, and a list of that region's top 10 customers should update instantly, spilling into cells next to the drop-down.**
  <details><summary>Model answer</summary>

  **Dynamic arrays**: for example `FILTER` to keep the region's rows, `SORT` to rank them, and `TAKE` (newer Microsoft 365) to keep 10. The result recalculates as soon as the drop-down changes, with no refresh step. A PivotTable can show a top 10 with a value filter but needs a refresh or slicer interaction and has its own layout. Power Query is for preparing the source Table behind it.
  </details>
- [ ] **4. You have 270,000 transaction rows plus separate product, customer and store tables. You need revenue by product brand and store country, and a count of distinct customers.**
  <details><summary>Model answer</summary>

  **Power Pivot / Data Model with DAX.** Load the tables with Power Query, relate them in a star schema, and write measures such as `Total Revenue` and `Unique Customers := DISTINCTCOUNT(Transactions[customer_id])`. Distinct Count in a PivotTable needs the Data Model. Flattening everything with merges and lookups would duplicate attributes across hundreds of thousands of rows. A plain PivotTable on one table can't use fields from unrelated tables.
  </details>
- [ ] **5. A colleague sends a workbook with months as columns (Jan, Feb, Mar, …) and wants totals by month and product.**
  <details><summary>Model answer</summary>

  **Power Query**: unpivot the month columns into `Month` and `Value` rows, then build a PivotTable on the tidy table. If the sheet is small, a one-off, and won't be refreshed, a formula approach is acceptable, but the unpivot step is what makes later analysis easy.
  </details>
- [ ] **6. You need a distinct, alphabetically sorted list of product categories to feed a data-validation drop-down, and it should grow when new categories appear.**
  <details><summary>Model answer</summary>

  **Dynamic arrays**: `=SORT(UNIQUE(tblProducts[Category]))`, used as the validation source with the spill reference (`#`). A PivotTable can list distinct categories but doesn't spill into a range that validation can point to as easily, and needs refreshing. If categories come from several files, combine them with Power Query first.
  </details>
- [ ] **7. Two yearly extracts use slightly different column names and one has extra spaces in customer IDs. You need one clean table for analysis.**
  <details><summary>Model answer</summary>

  **Power Query**: clean each query (Trim, rename columns so they match), then append. The steps are repeatable and visible in Applied Steps. Formulas like `TRIM` and `VSTACK` can work for small one-off cases, but the cleaning isn't recorded as a refreshable pipeline. PivotTables come after, to summarize the combined table.
  </details>
- [ ] **8. Finance asks for a one-page KPI sheet: revenue, profit margin and distinct customers by quarter, with year-over-year change, from a multi-table model.**
  <details><summary>Model answer</summary>

  **Power Pivot / DAX measures** in a PivotTable (or CUBE functions): margin with `DIVIDE`, distinct customers with `DISTINCTCOUNT`, and time comparisons using a date table. A normal PivotTable can show sums and averages by quarter but not distinct counts or reusable ratio measures across related tables. Dynamic arrays suit a fixed KPI layout fed by `SUMIFS`, but get awkward across several related tables.
  </details>

---

## Production Excel Standards & Must-Do Checklist

Reference checklist. These boxes are not counted in the progress table.

For a one-page sign-off version to tick at the end of the 25 days, use the [Production Workbook Checklist](production_workbook_checklist.md).

### Production workbook architecture

- [ ] Keep raw source files unchanged in a separate folder; import them with Power Query instead of copy-paste.
- [ ] Use separate layers: Raw → Staging → Calc → Output, plus a Checks sheet and a Documentation sheet.
- [ ] Put assumptions (rates, targets, thresholds) in labelled input cells or named ranges, never hardcoded inside formulas.
- [ ] Use Excel Tables and structured references for data and formula sources.
- [ ] Keep a Documentation sheet with sources, refresh steps, KPI definitions, assumptions and a change log.

### Formula and performance hygiene

- [ ] Prefer XLOOKUP (or INDEX/MATCH) over VLOOKUP; use `IFNA` for expected "not found" cases.
- [ ] Avoid volatile functions (`OFFSET`, `INDIRECT`, `TODAY`, `NOW`, `RAND`) in large models where possible.
- [ ] Avoid whole-column references in heavy formulas and limit conditional formatting ranges to the data.
- [ ] Use `LET` to name repeated calculations and `LAMBDA` for reusable business rules.
- [ ] Keep formulas consistent across rows; scan with Show Formulas.
- [ ] Don't hide errors with `IFERROR(..., 0)` before understanding them.

### Power Query and Data Model best practices

- [ ] Use staging queries (connection only) and reference them from output queries.
- [ ] Use parameters for folder paths and other values that change between users or environments.
- [ ] Use From Folder for monthly files so new files load on refresh.
- [ ] Set data types explicitly, using locale for dates and keeping ID columns as text when they have leading zeros.
- [ ] Build a star schema: fact tables and dimension tables, one-to-many relationships with unique keys on the one side.
- [ ] Write measures for aggregations, and use `CALCULATE` to change filter context.
- [ ] Add data-quality checks: row counts, totals, duplicates, blanks and unmatched keys, reviewed after every refresh.

### Governance and version hygiene

- [ ] Protect formula and output sheets; unlock only input cells; use data validation for inputs.
- [ ] Don't enable macros from unknown sources.
- [ ] Use clear, versioned file names and keep backups before major changes.
- [ ] Remove external links and sensitive data that aren't needed before sharing.

### High-yield shortcut quick reference

| Task | Windows shortcut |
| --- | --- |
| Create a Table | `Ctrl+T` (or `Ctrl+L`) |
| AutoSum | `Alt+=` |
| Toggle absolute/relative reference | `F4` |
| Show formulas | `Ctrl+`` |
| Jump to edge of data region | `Ctrl+Arrow` |
| Select to edge of data region | `Ctrl+Shift+Arrow` |
| Fill down / fill right | `Ctrl+D` / `Ctrl+R` |
| Edit cell | `F2` |
| Chart on a chart sheet | `F11` |
| Next / previous sheet | `Ctrl+Page Down` / `Ctrl+Page Up` |
| Go to Data tab | `Alt+A` |
| Go to Formulas tab | `Alt+M` |
| Hide rows / columns | `Ctrl+9` / `Ctrl+0` |
| Paste Special | `Ctrl+Alt+V` |

More shortcuts: [CommonExcelWindowsShortcuts-01.pdf](https://github.com/yash9614/xlr__/blob/main/CommonExcelWindowsShortcuts-01.pdf).

### High-yield formula quick reference

| Need | Formula |
| --- | --- |
| Conditional sum, several conditions | `=SUMIFS(sum_range, range1, criteria1, range2, criteria2)` |
| Conditional count | `=COUNTIFS(range1, criteria1, range2, criteria2)` |
| Modern lookup | `=XLOOKUP(value, lookup_array, return_array, "Not found")` |
| Lookup left or right | `=INDEX(return_range, MATCH(value, lookup_range, 0))` |
| Filter rows | `=FILTER(array, (cond1)*(cond2), "None")` |
| Distinct sorted list | `=SORT(UNIQUE(range))` |
| Whole spill range | `=SUM(E2#)` |
| Month key | `=TEXT(date, "yyyy-mm")` |
| Month end | `=EOMONTH(date, 0)` |
| Working days | `=NETWORKDAYS(start, end, holidays)` |
| Totals that follow filters | `=SUBTOTAL(109, Table1[Amount])` |
| Combine text with delimiter | `=TEXTJOIN(", ", TRUE, range)` |
| Split text | `=TEXTSPLIT(text, ", ")` |
| Named intermediate values | `=LET(x, calculation, result)` |
| Custom function | `=LAMBDA(a, b, calculation)` |
| Loan payment | `=PMT(rate/12, nper, pv)` |
| DAX total | `Total Revenue := SUM(Orders[OrderTotal])` |
| DAX distinct count | `Unique Customers := DISTINCTCOUNT(Orders[CustomerID])` |
| DAX filtered measure | `West Revenue := CALCULATE([Total Revenue], Orders[Region] = "West")` |

## Next Steps: Business Case Studies and Career Roadmap

- [Business Analytics Case Studies in Excel and Power BI](BUSINESS-ANALYTICS-CASE-STUDIES.md): apply Days 11–23 to retail and healthcare analysis.
- [Industry Upskilling Roadmap](INDUSTRY-UPSKILLING-ROADMAP.md): continue from Excel into SQL, pandas, BI and analytics engineering.
- [Power Query Recipe Book](POWER-QUERY-RECIPES.md), [Dynamic Array and LAMBDA Cookbook](DYNAMIC-ARRAY-LAMBDA-COOKBOOK.md), [DAX Patterns](DAX-PATTERNS.md), [Excel Interview Q&A](EXCEL-INTERVIEW-QA.md) and [Dashboard Build Checklist](DASHBOARD-BUILD-CHECKLIST.md): deeper practice after the 25 days.
