# Dynamic Array and LAMBDA Cookbook

Day 15 introduces `FILTER`, `UNIQUE`, `SORT`, `SORTBY` and `SEQUENCE`. Day 22 introduces `LET` and `LAMBDA`. This cookbook shows complete formulas for common analyst tasks, with the result you should see on a small sample.

Sample table `Sales` (an Excel Table):

| Region | Product | Amount |
| --- | --- | ---: |
| North | Tea | 100 |
| South | Tea | 80 |
| North | Coffee | 150 |
| East | Coffee | 40 |
| South | Tea | 20 |

Excel 365 is the target; older Excel versions do not support these functions. These formulas were not executed in Excel in this pass. The results shown were calculated independently from the sample with pandas, so check them in Excel when you practise.

## 1. Distinct sorted list

```excel
=SORT(UNIQUE(Sales[Region]))
```

Result: East, North, South.

Use the spill reference, such as `E2#`, as the source of a drop-down so new regions appear automatically.

## 2. Filter with two conditions

```excel
=FILTER(Sales, (Sales[Region]="North")*(Sales[Amount]>=100), "No rows")
```

Result: the two North rows, Tea 100 and Coffee 150.

Multiply conditions for AND. Add conditions for OR. Always provide the `if_empty` argument so a blank result is not mistaken for an error.

## 3. Top rows after sorting

```excel
=TAKE(SORT(Sales, 3, -1), 3)
```

Result: North Coffee 150, North Tea 100, South Tea 80.

`SORT` column index 3 is `Amount`. `-1` sorts descending. `TAKE` returns the first rows of that sorted spill.

## 4. Lookup that returns several columns

```excel
=XLOOKUP("Coffee", Sales[Product], CHOOSECOLS(Sales, 1, 3), "Not found")
```

`XLOOKUP` returns the first match only. To return every matching row, use `FILTER`:

```excel
=FILTER(CHOOSECOLS(Sales, 1, 3), Sales[Product]="Coffee")
```

Result: North 150 and East 40.

## 5. Stack and combine arrays

```excel
=VSTACK({"Region","Amount"}, HSTACK(UNIQUE(Sales[Region]), SUMIF(Sales[Region], UNIQUE(Sales[Region]), Sales[Amount])))
```

This builds a small summary without a PivotTable. Check the total against `SUM(Sales[Amount])`, which is 390.

## 6. Running total with SCAN

```excel
=SCAN(0, Sales[Amount], LAMBDA(acc, value, acc + value))
```

Result: 100, 180, 330, 370, 390.

`SCAN` returns every intermediate value. `REDUCE` returns only the final value:

```excel
=REDUCE(0, Sales[Amount], LAMBDA(acc, value, acc + value))
```

Result: 390.

## 7. Row-wise calculation with BYROW

```excel
=BYROW(Sales[[Region]:[Amount]], LAMBDA(row, INDEX(row, 3)))
```

For a margin calculation, pass the revenue and cost columns and use `MAP`:

```excel
=MAP(Sales[Amount], LAMBDA(amount, amount * 0.9))
```

Result: 90, 72, 135, 36, 18.

## 8. Named LAMBDA for a reusable rule

In Name Manager, define:

```excel
NetAmount = LAMBDA(amount, discount, amount * (1 - discount))
```

Then call it like a built-in function:

```excel
=NetAmount(Sales[Amount], 0.1)
```

Keep business rules in named functions so the same definition is used everywhere.

## 9. LET for readable steps

```excel
=LET(
    regions, UNIQUE(Sales[Region]),
    totals, SUMIF(Sales[Region], regions, Sales[Amount]),
    SORTBY(HSTACK(regions, totals), totals, -1)
)
```

Result: North 250, South 100, East 40.

`LET` names intermediate results. It does not spill a name outside the formula.

## 10. Dynamic calendar labels

```excel
=TEXT(DATE(2026, 1, 1) + SEQUENCE(3, 1, 0, 1), "yyyy-mm-dd")
```

Result: 2026-01-01, 2026-01-02, 2026-01-03.

Use `SEQUENCE` to generate dates, row numbers or month starts without dragging formulas down.

## Checks

- [ ] Spill ranges are not blocked, and the formula is not placed inside a Table.
- [ ] `FILTER` includes an `if_empty` value.
- [ ] Summary formulas reconcile to `SUM(Sales[Amount])`.
- [ ] Named LAMBDA functions are documented in the workbook notes.

Related: [Day 15](excel_tracker.md#day-15-dynamic-arrays-filter-unique-sort-sortby-sequence-and-spill-ranges), [Day 22](excel_tracker.md#day-22-production-workbook-architecture-and-advanced-formulas-let-lambda), [Excel interview Q&A](EXCEL-INTERVIEW-QA.md).
