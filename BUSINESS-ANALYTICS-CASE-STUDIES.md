# Business Analytics Case Studies in Excel and Power BI

These case studies use the monthly order files already in this repo to practise the analysis patterns found in retail and healthcare BI projects. The [25-day tracker](excel_tracker.md) teaches each tool separately; here you combine Power Query, dynamic arrays, the Data Model and dashboard design into one finished report.

**Sources:** inspired by [Fischer Morrow Market Analytics](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics) (GPL-3.0), [Massachusetts General Hospital KPI Analysis](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis) (GPL-3.0), [power-bi-portfolio](https://github.com/faizanxmulla/power-bi-portfolio) (MIT; includes Flavor Fusion and a student survey) and [Walmart sales analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/walmart-sales-analysis) (MIT). This guide, its formulas and its exercises were written independently. No datasets or workbooks were copied from those repositories; their linked repositories remain the place to inspect the originals.

**Requires:** Microsoft 365 for dynamic arrays, `LET` and `LAMBDA`. `GROUPBY` and `PIVOTBY` are available only in newer Microsoft 365 builds; alternatives are given. Power Pivot is available in Excel for Windows. The DAX measures also work in Power BI Desktop.

Continue with the [industry upskilling roadmap](INDUSTRY-UPSKILLING-ROADMAP.md).

## Case study 1: Why did orders drop in December?

You are the analyst for an internal ordering team. Leadership sees that order value fell in December and wants to know where the change happened and what to do next.

### 1. Define the question and the metrics

Before opening Power Query, write down:

| Item | Definition for this exercise |
| --- | --- |
| Grain | One row per order; `OrderID` is unique |
| Revenue | Sum of `OrderTotal`, excluding orders whose `Status` is `Cancelled` |
| Orders | Count of distinct non-cancelled `OrderID` values |
| Average order value (AOV) | Revenue ÷ orders |
| Customers | Distinct `CustomerID` values, not customer names |
| Gross margin | Revenue − `Units` × `UnitCost` |
| Late shipment rate | Shipped, non-cancelled orders with `ShippedDate` after `SLADueDate` ÷ shipped, non-cancelled orders |

The retail source project separates revenue, order volume and AOV, which helps explain a decline: revenue changes because there are fewer orders, because each order is smaller, or both. Only October–December 2025 are available here, so compare months and label the comparison as month-over-month. Do not call it year-over-year or seasonal growth.

### 2. Build a refreshable Power Query pipeline

Copy `Orders_2025-10.csv`, `Orders_2025-11.csv` and `Orders_2025-12.csv` into a dedicated folder. Leave out the duplicate downloads with `(1)` in their names. Create a text parameter named `DataFolder` under **Home → Manage Parameters**, then use **Home → Advanced Editor** to create a query named `RawOrders`:

```powerquery
let
    Files = Folder.Files(DataFolder),
    Csv = Table.SelectRows(
        Files,
        each [Extension] = ".csv"
            and Text.StartsWith([Name], "Orders_2025-")
            and not Text.Contains([Name], "(1)")
    ),
    Parsed = Table.AddColumn(
        Csv, "Data",
        each Table.PromoteHeaders(
            Csv.Document([Content], [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
            [PromoteAllScalars = true]
        )
    ),
    Selected = Table.SelectColumns(Parsed, {"Name", "Data"}),
    Expanded = Table.ExpandTableColumn(
        Selected, "Data", "Data",
        {"OrderID", "OrderDate", "CustomerID", "CustomerName", "Department", "Region",
         "OrderType", "ProductCategory", "SKU", "Priority", "Status", "ShipMethod",
         "SLADueDate", "ShippedDate", "Units", "UnitCost", "UnitPrice", "DiscountRate", "OrderTotal"}
    ),
    Renamed = Table.RenameColumns(Expanded, {{"Name", "SourceFile"}})
in
    Renamed
```

This query keeps the source file name for reconciliation. Disable **Enable load** for `RawOrders`, then reference it in a new query named `Orders`:

```powerquery
let
    Source = RawOrders,
    BlankToNull = Table.TransformColumns(
        Source,
        List.Transform(
            Table.ColumnNames(Source),
            (c) => {c, each if _ = "" then null else _}
        )
    ),
    Typed = Table.TransformColumnTypes(
        BlankToNull,
        {
            {"OrderID", type text}, {"OrderDate", type date}, {"CustomerID", type text},
            {"CustomerName", type text}, {"Region", type text}, {"ProductCategory", type text},
            {"SKU", type text}, {"Status", type text}, {"SLADueDate", type date},
            {"ShippedDate", type date}, {"Units", Int64.Type},
            {"UnitCost", type number}, {"UnitPrice", type number},
            {"DiscountRate", type number}, {"OrderTotal", type number}
        },
        "en-US"
    ),
    CleanName = Table.TransformColumns(
        Typed,
        {{"CustomerName", each if _ = null then null else Text.Combine(
            List.Select(Text.Split(Text.Trim(_), " "), (part) -> part <> ""), " "
        ), type nullable text}}
    ),
    CleanRegion = Table.AddColumn(
        CleanName, "RegionClean",
        each let r = if [Region] = null then "" else Text.Trim([Region])
             in if r = "C" or r = "Central" then "Central"
                else if r = "E" or r = "East" then "East"
                else if r = "W" or r = "West" then "West"
                else if r = "" then "Unknown"
                else "Check: " & r,
        type text
    ),
    Month = Table.AddColumn(CleanRegion, "MonthStart", each Date.StartOfMonth([OrderDate]), type date),
    Included = Table.AddColumn(Month, "IncludeInRevenue", each [Status] <> "Cancelled", type logical)
in
    Included
```

Retaining cancelled orders with a flag lets the dashboard show cancellation counts and lets you reconcile back to the raw files. If a new region code appears, the `Check: ` prefix makes it visible instead of silently grouping it with unknown regions.

### 3. Add data-quality checks before building charts

Reference `RawOrders` and `Orders` to create a connection-only or worksheet query named `DataChecks`:

```powerquery
let
    RawCount = Table.RowCount(RawOrders),
    CleanCount = Table.RowCount(Orders),
    DuplicateOrders = Table.RowCount(
        Table.SelectRows(
            Table.Group(Orders, {"OrderID"}, {{"N", each Table.RowCount(_), Int64.Type}}),
            each [N] > 1
        )
    ),
    Checks = #table(
        type table [Check = text, Value = number, Expected = nullable number],
        {
            {"Raw rows", RawCount, 196},
            {"Clean rows", CleanCount, 196},
            {"Duplicate order IDs", DuplicateOrders, 0},
            {"Missing order dates", List.Count(List.Select(Orders[OrderDate], each _ = null)), 0},
            {"Zero or negative order totals", List.Count(List.Select(Orders[OrderTotal], each _ <= 0)), 0},
            {"Unknown regions", List.Count(List.Select(Orders[RegionClean], each _ = "Unknown")), null},
            {"Unrecognised regions", List.Count(List.Select(Orders[RegionClean], each Text.StartsWith(_, "Check:"))), 0}
        }
    )
in
    Checks
```

The row-count expectations apply only to the three supplied files; clear them or update them when adding a new month. Unknown regions are a monitoring value rather than an automatic failure.

**Checkpoint:** 196 raw rows, 196 unique orders and 196 clean rows. Total `OrderTotal` is 46,663.38. There are 11 cancelled orders, leaving 185 orders worth 44,469.51. Nine orders have no region.

Also compare customer identifiers with names: the 196 orders contain 123 distinct `CustomerID` values but only 85 distinct cleaned customer names. Several different IDs share a name, so counting or merging customers by name would undercount customers. The retail source lists similar anomalies, such as zero-price orders, unknown country codes and missing refund records, in a separate caveats section.

### 4. Create dimensions and load the Data Model

Reference `Orders` to create a query named `Customers`:

```powerquery
let
    Selected = Table.SelectColumns(Orders, {"CustomerID", "CustomerName"}),
    Unique = Table.Distinct(Selected, {"CustomerID"})
in
    Unique
```

Each customer ID has only one cleaned name in these files. For a changing customer dimension, sort by update date first and decide which record to keep.

Then create a blank query named `Calendar`:

```powerquery
let
    Start = #date(2025, 1, 1),
    End = #date(2025, 12, 31),
    Dates = List.Dates(Start, Duration.Days(End - Start) + 1, #duration(1, 0, 0, 0)),
    T = Table.FromList(Dates, Splitter.SplitByNothing(), {"Date"}),
    Typed = Table.TransformColumnTypes(T, {{"Date", type date}}),
    Year = Table.AddColumn(Typed, "Year", each Date.Year([Date]), Int64.Type),
    MonthNo = Table.AddColumn(Year, "MonthNo", each Date.Month([Date]), Int64.Type),
    MonthName = Table.AddColumn(MonthNo, "Month", each Date.ToText([Date], "MMM yyyy", "en-US"), type text)
in
    MonthName
```

Load `Orders`, `Customers` and `Calendar` to the Data Model (**Close & Load To → Only Create Connection → Add this data to the Data Model**). Also load `Orders` to a worksheet table named `Orders` if you want to practise the worksheet formulas below. To use both, load `Orders` to a table and enable the Data Model option, or create a referenced copy.

Create one-to-many relationships:
- `Customers[CustomerID]` → `Orders[CustomerID]`
- `Calendar[Date]` → `Orders[OrderDate]`

Keep filters single-direction from each dimension to `Orders`. In Power BI Desktop, mark `Calendar` as a date table. If you add refunds later, keep them as a separate fact table at their own grain rather than joining refund rows onto orders.

### 5. Write DAX measures for trends and concentration

```dax
Revenue :=
CALCULATE (
    SUM ( Orders[OrderTotal] ),
    KEEPFILTERS ( Orders[IncludeInRevenue] = TRUE () )
)

Order Count :=
CALCULATE (
    DISTINCTCOUNT ( Orders[OrderID] ),
    KEEPFILTERS ( Orders[IncludeInRevenue] = TRUE () )
)

AOV := DIVIDE ( [Revenue], [Order Count] )

Gross Margin :=
CALCULATE (
    SUMX ( Orders, Orders[OrderTotal] - Orders[Units] * Orders[UnitCost] ),
    KEEPFILTERS ( Orders[IncludeInRevenue] = TRUE () )
)

Revenue PM :=
CALCULATE ( [Revenue], DATEADD ( Calendar[Date], -1, MONTH ) )

MoM % :=
DIVIDE ( [Revenue] - [Revenue PM], [Revenue PM] )

Category Share :=
DIVIDE (
    [Revenue],
    CALCULATE ( [Revenue], REMOVEFILTERS ( Orders[ProductCategory] ) )
)

Cancelled Orders :=
CALCULATE (
    DISTINCTCOUNT ( Orders[OrderID] ),
    KEEPFILTERS ( Orders[Status] = "Cancelled" )
)
```

`KEEPFILTERS` intersects the measure's condition with existing filters instead of replacing them. The share measure removes only the category filter, so region and date slicers still apply.

Previous-month measures need a sensible comparison period. January 2025 through September 2025 contain no orders, so October's previous-month value is blank. A simple display measure can hide MoM % when the comparison month is outside the available data. Likewise, `SAMEPERIODLASTYEAR` cannot produce a meaningful year-over-year result from these three files.

For customer behaviour, add:

```dax
Active Customers :=
CALCULATE (
    DISTINCTCOUNT ( Orders[CustomerID] ),
    KEEPFILTERS ( Orders[IncludeInRevenue] = TRUE () )
)

Repeat Customers :=
COUNTROWS (
    FILTER (
        VALUES ( Orders[CustomerID] ),
        CALCULATE (
            DISTINCTCOUNT ( Orders[OrderID] ),
            KEEPFILTERS ( Orders[IncludeInRevenue] = TRUE () )
        ) > 1
    )
)

Revenue Top 3 Categories :=
VAR TopCategories =
    TOPN (
        3,
        VALUES ( Orders[ProductCategory] ),
        [Revenue],
        DESC
    )
RETURN
    CALCULATE ( [Revenue], KEEPFILTERS ( TopCategories ) )
```

The repeat-customer measure counts customers with more than one order **within the current filter context**; a customer can be a repeat customer for the quarter but not within a single month. Across the whole quarter, 48 of 120 active customers placed more than one non-cancelled order. `TOPN` can return more than three categories when there are ties.

### 6. Build the same report with worksheet formulas

Assume `Orders` is the worksheet table. On a `Report` sheet, put `All`, `Central`, `East`, `West` or `Unknown` in `B1` using data validation.

**Monthly summary** in `A4` (Microsoft 365 with `GROUPBY`):

```excel
=LET(
    region, $B$1,
    data, FILTER(
        HSTACK(Orders[MonthStart], Orders[OrderTotal]),
        (Orders[IncludeInRevenue]=TRUE) *
        ((region="All") + (Orders[RegionClean]=region)),
        "No orders"
    ),
    GROUPBY(CHOOSECOLS(data, 1), CHOOSECOLS(data, 2), SUM, 0, 0)
)
```

**Category summary without `GROUPBY`**, in `E4`:

```excel
=LET(
    region, $B$1,
    cats, UNIQUE(Orders[ProductCategory]),
    totals, MAP(cats, LAMBDA(c,
        SUMPRODUCT(
            (Orders[ProductCategory]=c) *
            (Orders[IncludeInRevenue]=TRUE) *
            ((region="All") + ((region<>"All") * (Orders[RegionClean]=region))) *
            Orders[OrderTotal]
        )
    )),
    SORTBY(HSTACK(cats, totals), totals, -1)
)
```

`SUMPRODUCT` multiplies conditions row by row, and the first condition for `All` includes every region, including `Unknown`.

**Reusable named LAMBDA:** open **Formulas → Name Manager**, create `GrowthRate` and save:

```excel
=LAMBDA(current, previous,
    IF(OR(previous=0, previous=""), NA(), (current-previous)/previous)
)
```

With monthly revenue in `A4:B6` as produced by the first formula, enter `=GrowthRate(B5,B4)` in `C5` and fill down to `C6`. Returning `#N/A` makes a missing comparison visible and prevents Excel charts from plotting a misleading zero.

**Lookup with a fallback:** to return the revenue for a category entered in `H1`, using the category summary spilled from `E4`:

```excel
=XLOOKUP(H1, CHOOSECOLS(E4#, 1), CHOOSECOLS(E4#, 2), 0)
```

### 7. Design the dashboard

| Area | Content | Why it belongs there |
| --- | --- | --- |
| Top strip | Report title, data period, last refresh date, region and month slicers | Readers immediately know what is filtered |
| First row | Revenue, orders, AOV, active customers, late shipment rate; each with change vs previous month | Answers the main question in a few seconds |
| Middle left | Line or column chart of monthly revenue | Shows when the decline happened |
| Middle right | Horizontal bar chart of revenue change by category, sorted | Shows which categories caused it |
| Bottom left | Customer split: one-time vs repeat | Supports retention decisions |
| Bottom right | Short insight and recommended action | Connects the chart to a decision |

Use grey for most marks and one accent colour for the category you want the reader to notice. Sort bars by value, start bar axes at zero, and avoid dual axes unless both series are clearly labelled. Connect every slicer to every relevant PivotTable through **Report Connections**; worksheet formula reports need their own linked input cell.

The Flavor Fusion Power BI project splits its report into themed pages with navigation buttons. The student survey project moves from separate visual examples to a final page combining KPI cards, filters and charts. For this case, one overview page plus an optional detail page is enough.

### 8. Check your numbers and write the recommendation

| Month | Non-cancelled orders | Revenue |
| --- | ---: | ---: |
| October 2025 | 65 | 15,201.32 |
| November 2025 | 64 | 18,307.33 |
| December 2025 | 56 | 10,960.86 |
| **Total** | **185** | **44,469.51** |

Overall AOV is 240.38, and gross margin is 10,288.01. Hardware and Paper & Printing together contribute 20,721.02, or 46.6% of revenue. Of 95 non-cancelled orders that have a shipping date, 34 shipped late (35.8%).

**Example finding:** Revenue fell 40.1% from November to December. Orders fell from 64 to 56 (12.5%), and AOV fell from about 286.05 to about 195.73 (31.6%), so smaller orders explain more of the decline than the number of orders.

To separate the two effects, use:
- Order-volume effect = (December orders − November orders) × November AOV
- AOV effect = December orders × (December AOV − November AOV)

The two effects sum to the total revenue change of −7,346.47.

Write the final summary in this order:
1. **Answer:** what changed, by how much, and over which period.
2. **Drivers:** the two or three segments contributing most.
3. **Action:** a specific next step, its owner and the metric to monitor.
4. **Caveats:** missing regions, cancelled-order rules, incomplete periods and anything the data cannot establish.

Before recommending an expansion of the loyalty or repeat-customer programme, ask whether `CustomerID` identifies a person or an account and whether repeat customers were already more active before any programme existed. The retail source project found higher spending among loyalty members, but such a comparison does not by itself show that membership caused the difference. Use a controlled test where possible.

## Case study 2: A healthcare KPI definition and readmission report

This exercise adapts the measurement problems in the [hospital KPI project](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis). That project uses synthetic data. Build the small table below yourself and name it `Encounters`.

| EncounterID | PatientID | Type | Admit | Discharge | Cost |
| --- | --- | --- | --- | --- | ---: |
| E1 | P1 | Inpatient | 2026-01-01 08:00 | 2026-01-03 08:00 | 12000 |
| E2 | P1 | Inpatient | 2026-01-20 08:00 | 2026-01-22 20:00 | 9000 |
| E3 | P1 | Outpatient | 2026-01-25 09:00 | 2026-01-25 10:00 | 500 |
| E4 | P2 | Inpatient | 2026-01-10 10:00 | 2026-01-11 10:00 | 8000 |
| E5 | P2 | Inpatient | 2026-02-20 10:00 | 2026-02-21 10:00 | 7000 |
| E6 | P3 | Inpatient | 2026-02-25 08:00 | 2026-02-27 08:00 | 10000 |

### Agree on definitions first

Record the answers to these questions on a documentation sheet:
- Is a readmission counted within 30, 60 or 90 days?
- Does the interval start at the previous admission or the previous discharge?
- Must the next admission be for the same condition?
- Which encounter types count, and how are transfers or daily split records handled?
- What happens to recent discharges that have not yet had a full follow-up window?

For this exercise, a readmission index case is an **inpatient discharge followed by another inpatient admission of the same patient within 30 days after discharge**. Consider every later inpatient admission in time order. Use **2026-03-10** as the data cutoff and exclude index discharges after 2026-02-08 from the rate because their 30-day follow-up is incomplete.

### Add calculated columns in Power Query

Load `Encounters` to Power Query and apply:

```powerquery
let
    Source = Excel.CurrentWorkbook(){[Name="Encounters"]}[Content],
    Typed = Table.TransformColumnTypes(Source, {
        {"EncounterID", type text}, {"PatientID", type text}, {"Type", type text},
        {"Admit", type datetime}, {"Discharge", type datetime}, {"Cost", type number}
    }),
    Hours = Table.AddColumn(
        Typed, "StayHours",
        each Duration.TotalHours([Discharge] - [Admit]), type number
    ),
    Inpatient = Table.Buffer(
        Table.Sort(
            Table.SelectRows(Hours, each [Type] = "Inpatient"),
            {{"PatientID", Order.Ascending}, {"Admit", Order.Ascending}}
        )
    ),
    NextAdmit = Table.AddColumn(
        Hours, "NextInpatientAdmit",
        (row) =>
            if row[Type] <> "Inpatient" then null
            else
                List.Min(
                    Table.SelectRows(
                        Inpatient,
                        (other) => other[PatientID] = row[PatientID]
                            and other[Admit] >= row[Discharge]
                    )[Admit]
                ),
        type nullable datetime
    ),
    Cutoff = #datetime(2026, 3, 10, 0, 0, 0),
    Eligible = Table.AddColumn(
        NextAdmit, "Eligible30",
        each [Type] = "Inpatient" and [Discharge] + #duration(30, 0, 0, 0) <= Cutoff,
        type logical
    ),
    Readmitted = Table.AddColumn(
        Eligible, "Readmitted30",
        each if [Eligible30] then
            [NextInpatientAdmit] <> null
                and [NextInpatientAdmit] <= [Discharge] + #duration(30, 0, 0, 0)
        else null,
        type nullable logical
    )
in
    Readmitted
```

The nested search is fine for a practice table. For millions of encounters, sort and pair adjacent admissions in SQL or the warehouse. Buffering also matters here because `Inpatient` is reused for every row.

### DAX and expected results

Add the result to the Data Model as `EncounterFacts`:

```dax
Eligible Discharges :=
CALCULATE (
    COUNTROWS ( EncounterFacts ),
    EncounterFacts[Eligible30] = TRUE ()
)

Readmissions :=
CALCULATE (
    COUNTROWS ( EncounterFacts ),
    EncounterFacts[Readmitted30] = TRUE ()
)

Readmission Rate :=
DIVIDE ( [Readmissions], [Eligible Discharges] )

Median Inpatient Stay Hours :=
CALCULATE (
    MEDIAN ( EncounterFacts[StayHours] ),
    EncounterFacts[Type] = "Inpatient"
)
```

E1, E2, E4 and E5 are eligible. Only E1 is followed by an inpatient admission within 30 days (E2, 17 days later). E3 is outpatient. P2 returns on 20 February, 40 days after E4's discharge. E6 is too recent to evaluate. The readmission rate is therefore **1 ÷ 4 = 25%**. Inpatient stays are 48, 60, 24, 24 and 48 hours; the median is **48 hours**.

Show inpatient and outpatient encounters separately. The source report's overall average stay mixes short outpatient visits with much longer admissions, which can hide changes in either group. For any dashboard with small patient groups, suppress or aggregate counts that could identify a person.

## Interview questions

**1. Revenue dropped last month. How would you investigate it in Excel?**

First reconcile the data: refresh dates, missing files, duplicates and changes in definitions. Then break revenue into orders × AOV and compare both with the previous period and, if available, the same period last year. Break the change down by category, region and customer type, and finish with a quantified driver, an action and caveats.

**2. Why use a separate calendar table for time-intelligence measures?**

DAX time-intelligence functions need a continuous set of dates. A calendar also provides consistent month, quarter and weekday labels and keeps dates with no transactions visible.

**3. When would you choose Power Query over worksheet formulas?**

Use Power Query for repeatable importing, cleaning, combining and reshaping before analysis. Use worksheet formulas for interactive calculations and small reports that should respond immediately to a user's input. Use DAX when several related tables need measures that respond to slicers.

**4. How do you show that two groups differ without claiming causation?**

State the observed difference and the population compared, check for differences in group mix, list confounders and propose an experiment or a stronger comparison, such as matching similar customers.

## Completion checklist

- [ ] Refreshing the folder query reproduces 196 orders and the control totals above.
- [ ] The Data Model has unique keys on the dimension side of every relationship.
- [ ] DAX totals match the worksheet formulas and `DataChecks`.
- [ ] The dashboard fits on one screen and shows its period, filters and refresh date.
- [ ] A five-sentence summary states the finding, driver, action and caveat.
- [ ] The healthcare exercise returns a 25% readmission rate with the stated definitions.
