# DAX Patterns

Day 21 covers relationships, basic measures and a first `CALCULATE`. This page collects patterns used in analyst reports: filter context, percentages of total, running totals and year-over-year comparisons.

Assume a star schema with `Sales` and a `Calendar` table marked as a date table. Measure names in brackets are existing measures.

DAX was not executed in a Power BI or Excel Data Model in this pass. The expected behaviour is described so you can check it against a PivotTable or a worksheet total.

## Filter context and CALCULATE

A measure is evaluated in the filter context of the current PivotTable cell, slicer and row.

```dax
Total Revenue := SUM(Sales[Revenue])

West Revenue :=
CALCULATE(
    [Total Revenue],
    Customers[Region] = "West"
)
```

`CALCULATE` changes the filter context. A filter argument on a column replaces an existing filter on that same column, unless you wrap it to preserve the existing filter.

```dax
West Revenue Keeping Slicers :=
CALCULATE(
    [Total Revenue],
    KEEPFILTERS(Customers[Region] = "West")
)
```

If a slicer already selects East, the `KEEPFILTERS` version returns blank instead of West revenue.

## Percent of total

```dax
Revenue % of Total :=
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(Sales))
)
```

`ALL(Sales)` removes filters from the sales table. If you want the percentage within the current year, remove only the category filter:

```dax
Revenue % of Year :=
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALLEXCEPT(Calendar, Calendar[Year]))
)
```

Use `DIVIDE` instead of `/` so a zero denominator returns blank rather than an error.

## Running total

```dax
Running Revenue :=
CALCULATE(
    [Total Revenue],
    FILTER(
        ALLSELECTED(Calendar[Date]),
        Calendar[Date] <= MAX(Calendar[Date])
    )
)
```

`ALLSELECTED` keeps the outer filters, such as a year slicer, while allowing the running total to include earlier dates in that selection. Check the last visible date: the running total should equal the selected total.

## Year to date

```dax
Revenue YTD :=
TOTALYTD([Total Revenue], Calendar[Date])
```

`TOTALYTD` needs a marked date table with contiguous dates. Compare it with a manual sum from 1 January through the current date.

## Year over year

```dax
Revenue Last Year :=
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(Calendar[Date])
)

Revenue YoY Change :=
[Total Revenue] - [Revenue Last Year]

Revenue YoY % :=
DIVIDE([Revenue YoY Change], [Revenue Last Year])
```

A missing prior year returns blank, not zero. Do not treat blank as no change.

## Month over month

```dax
Revenue Previous Month :=
CALCULATE(
    [Total Revenue],
    DATEADD(Calendar[Date], -1, MONTH)
)
```

For incomplete current months, compare the same number of days, or label the month as partial.

## Distinct counts

```dax
Active Customers := DISTINCTCOUNT(Sales[CustomerID])
```

Do not sum distinct counts across groups. A customer who bought in two regions is counted once overall and once in each region.

## Checks

- [ ] Measure totals match a worksheet or SQL control total.
- [ ] Percent-of-total measures add to 100% at the intended level.
- [ ] Running totals end at the selected total.
- [ ] Year-over-year blanks are explained when the prior period is missing.
- [ ] The calendar table is marked as a date table and covers every sales date.

Related: [Day 21](excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness), [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md), [dashboard build checklist](DASHBOARD-BUILD-CHECKLIST.md).
