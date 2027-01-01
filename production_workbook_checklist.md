# Production Workbook Checklist (one page)

Tick this list at the end of the 25 days, against your capstone workbook from [Day 23](excel_tracker.md#day-23-capstone-end-to-end-production-orders-report) after the audit on [Day 24](excel_tracker.md#day-24-auditing-performance-tuning-governance-and-version-hygiene). It pulls together the reference list in [Production Excel Standards & Must-Do Checklist](excel_tracker.md#production-excel-standards--must-do-checklist) at the bottom of the tracker and turns it into a sign-off sheet for one workbook. Where the two differ in wording, the tracker's list is the fuller reference; nothing here overrides it.

These boxes are not counted in the tracker's progress table.

**Workbook checked:** ______________________  **Version:** __________  **Date checked:** __________

## 1. Layers and structure

- [ ] Raw source files are kept unchanged in a separate folder (for example `raw/`) and imported with Power Query, never copy-pasted.
- [ ] The workbook has separate layers: **Raw → Staging → Calc → Output**, plus a **Checks** sheet and a **Documentation** sheet.
- [ ] Each layer has one job: staging cleans, calc computes, output presents; outputs are never typed over.
- [ ] Data and formula sources are Excel Tables (or Data Model tables) with clear names such as `tblOrders`, and formulas use structured references.
- [ ] Sheets are ordered and named by layer, and unused or leftover sheets are removed.

## 2. Parameterised Power Query

- [ ] Folder or file paths come from a **parameter** (for example `FolderPath`), not from a hardcoded path inside a query.
- [ ] Staging queries are connection-only and are referenced by the output queries.
- [ ] Monthly files are loaded with **From Folder**, so a new file is picked up on refresh.
- [ ] Data types are set explicitly (locale for dates; IDs with leading zeros kept as text).
- [ ] Applied steps are readable: renamed steps, no unnecessary steps, no steps that depend on column positions.

## 3. Reconciliation and control totals

- [ ] The Checks sheet compares **row counts** of each source with the loaded data.
- [ ] **Control totals** (for example total revenue or quantity) in the report match the source totals, or the difference is explained.
- [ ] Key figures are computed a second way (SUMIFS vs PivotTable vs DAX) and agree.
- [ ] Duplicate keys, blank keys and unmatched keys (Left Anti joins) are counted and reviewed.
- [ ] Checks show pass/fail flags and were reviewed after the last refresh.

## 4. Error checks and formula hygiene

- [ ] No unexpected error values (`#N/A`, `#VALUE!`, `#REF!`, `#DIV/0!`); expected "not found" cases use `IFNA`.
- [ ] Errors are not hidden with `IFERROR(..., 0)` before they are understood.
- [ ] Formulas are consistent across each column (checked with Show Formulas).
- [ ] No hardcoded constants inside formulas; rates, targets and thresholds sit in labelled input cells or named ranges.
- [ ] Volatile functions (`OFFSET`, `INDIRECT`, `TODAY`, `NOW`, `RAND`) and whole-column references are avoided in heavy formulas.

## 5. Data Model (if used)

- [ ] Star schema: fact tables and dimension tables, one-to-many relationships, unique keys on the one side.
- [ ] Aggregations are measures, and `CALCULATE` is used to change filter context.
- [ ] Measure results reconcile with the source totals.

## 6. Documentation

- [ ] The Documentation sheet lists purpose, sources, refresh steps, owner and KPI definitions.
- [ ] Assumptions (for example how blanks are labelled) are written down.
- [ ] A change log records what changed, when and why.
- [ ] The data flow (Raw → Staging → Calc → Output, with Checks) is drawn or described.

## 7. Version hygiene

- [ ] The file name is clear and versioned (for example `Production_Orders_Report_v1.xlsx`), with no unexplained `(1)` copies.
- [ ] A backup was saved before major changes.
- [ ] External links that aren't needed are removed.

## 8. Refresh test

- [ ] **Refresh All** completes without errors.
- [ ] After adding or changing a row in a source file, the queries, PivotTables and Checks update correctly.
- [ ] Moving the source folder and updating only the path parameter still refreshes correctly.
- [ ] Opening the file on another machine (or another folder) works after updating the parameter.

## 9. Protection and sharing

- [ ] Formula and output sheets are protected; only input cells are unlocked.
- [ ] Inputs use data validation where appropriate.
- [ ] Sensitive data that isn't needed is removed before sharing.
- [ ] Macros from unknown sources are not enabled.

---

**Sign-off:** all boxes ticked, or each unticked box has a note explaining why it doesn't apply.

Next: the [scenario interview prompts](excel_tracker.md#scenario-interview-prompts-choosing-the-right-tool) and the [additional practice datasets](practice_datasets.md).
