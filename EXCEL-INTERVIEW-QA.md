# Excel Interview Q&A

The 25-day tracker includes interview questions for each day, and the case studies include four scenario questions. This page collects practical questions that combine those topics. Each answer is directly below its question.

## 1. A monthly report is wrong after refresh. What do you check first?

Check whether every expected source file was included, whether headers changed, and whether row counts and control totals match the source. Then check merges for duplicated keys and filters that may exclude valid rows. Fix the pipeline before changing the dashboard.

## 2. When should you use Power Query instead of formulas?

Use Power Query when the same import, cleaning or combining steps must be repeated. Use formulas when the result should respond immediately to inputs on the sheet. A common design is Power Query for preparation and formulas or PivotTables for presentation.

## 3. What is the difference between append and merge?

Append stacks rows from tables with the same columns. Merge adds columns from another table by matching keys. After a merge, confirm that the row count did not increase unless a one-to-many relationship is intended.

## 4. How do you find records that failed to match in a merge?

Use a left anti join, or filter the left outer merge for nulls in the columns brought from the other table. Investigate key differences such as spaces, data types and spelling before treating the rows as genuinely unmatched.

## 5. Why unpivot a monthly report?

Analysis usually needs one row per entity and period. Unpivoting turns month columns into `Month` and `Amount` columns, which makes filtering, grouping and charting easier. Check that totals are unchanged and that total columns were not unpivoted as months.

## 6. What does a dynamic array formula do?

It returns multiple values that spill into neighbouring cells. `FILTER`, `UNIQUE`, `SORT` and `SEQUENCE` are common examples. `#SPILL!` means the spill range is blocked.

## 7. How do you combine conditions in FILTER?

Multiply conditions for AND and add them for OR. For example, `=FILTER(Sales, (Sales[Region]="North")*(Sales[Amount]>=100), "No rows")`.

## 8. What is LAMBDA useful for?

`LAMBDA` defines a reusable custom function without VBA. Save it in Name Manager and call it by name. Helper functions such as `MAP`, `BYROW`, `SCAN` and `REDUCE` apply a LAMBDA across arrays.

## 9. What is the difference between a measure and a calculated column?

A calculated column is computed for each row and stored in the model. A measure is computed at query time in the current filter context. Use measures for aggregations shown in PivotTables and dashboards.

## 10. What does CALCULATE do?

It evaluates an expression after changing the filter context. For example, it can compute revenue for one region. Be careful: a filter argument can replace an existing filter on the same column.

## 11. Why use a calendar table?

Time-intelligence functions need a continuous date table. A calendar also provides consistent year, month and weekday labels, and it keeps dates with no transactions available for reporting.

## 12. How do you calculate a year-over-year change in DAX?

Create a measure for the current revenue, a measure for the same period last year using `SAMEPERIODLASTYEAR`, and a difference or percentage change. If the prior year is missing, the result is blank, which should not be reported as zero change.

## 13. How do you show that a dashboard is reliable?

Show the data period and refresh date, reconcile KPI totals to the source, document metric definitions, and test that slicers affect the intended visuals. A dashboard that cannot be reconciled should not be used for decisions.

## 14. A stakeholder asks for "active customers". What do you ask?

Ask what action counts as active, over what time window, and whether cancelled or test accounts are excluded. Write the definition down and use it consistently in SQL, Excel and the dashboard.

## 15. How do you choose between a PivotTable and DAX?

Use a PivotTable for quick summaries of one table. Use the Data Model and DAX when you need relationships across tables, distinct counts, or time-intelligence measures.

## 16. What should you do before sharing a workbook?

Remove unused connections and hidden sensitive data, check external links, protect formula cells if needed, and confirm that a refresh works on another machine or with the documented folder path.

Related: [scenario interview prompts](excel_tracker.md#scenario-interview-prompts-choosing-the-right-tool), [dynamic array and LAMBDA cookbook](DYNAMIC-ARRAY-LAMBDA-COOKBOOK.md), [DAX patterns](DAX-PATTERNS.md).
