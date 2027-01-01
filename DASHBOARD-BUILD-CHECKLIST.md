# Dashboard Build Checklist

Use this checklist when turning a cleaned dataset into a dashboard for a decision. It complements the [production workbook checklist](production_workbook_checklist.md), which focuses on workbook structure, and the dashboard layout in the [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md).

## 1. Question and audience

- [ ] The business question is written in one sentence.
- [ ] The audience and the decision are named.
- [ ] Each KPI has a definition, grain, time window and exclusion rule.

## 2. Data

- [ ] Source files, refresh date and row counts are recorded.
- [ ] Cleaning steps are in Power Query or a script, not manual edits.
- [ ] Control totals reconcile to the source.
- [ ] Unmatched keys and rejected rows are counted.

## 3. Model

- [ ] Fact and dimension tables are separated where the Data Model is used.
- [ ] Dimension keys are unique.
- [ ] The calendar table covers the full date range and is marked as a date table.
- [ ] Measures are used for aggregations rather than repeated calculated columns.

## 4. Layout

- [ ] The title, period, filters and refresh date are visible.
- [ ] The main KPI cards are at the top, with a comparison to the previous period or target.
- [ ] Charts answer one question each and are sorted in a meaningful order.
- [ ] Bar charts start at zero.
- [ ] Colour is used to highlight, not to decorate.
- [ ] The page fits on one screen for the main decision.

## 5. Interaction

- [ ] Slicers are connected to every visual they should filter.
- [ ] Default filters match the question being answered.
- [ ] Tooltips or notes explain unusual metrics.

## 6. Review

- [ ] KPI values were checked a second way.
- [ ] A short written recommendation states the finding, evidence, action and caveat.
- [ ] Another person can refresh the dashboard from the documented steps.
- [ ] Sensitive data is removed before sharing.

Related: [Power Query recipe book](POWER-QUERY-RECIPES.md), [DAX patterns](DAX-PATTERNS.md), [industry upskilling roadmap](INDUSTRY-UPSKILLING-ROADMAP.md).
