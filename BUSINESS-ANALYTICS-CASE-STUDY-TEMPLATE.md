# Business Analytics Case Study Template

Use this template for a portfolio case study or a stakeholder request. It follows the structure used in the [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md): define the question, prepare the data, check the numbers, then write a recommendation.

Copy the headings into your project notes. Fill each section before building charts. A worked mini-example follows the blank template.

## 1. Stakeholder brief

| Item | Write this down |
| --- | --- |
| Stakeholder | Who asked, and who decides |
| Decision | What decision this analysis should change |
| Business question | One sentence |
| Time period | The period being compared, and the comparison period |
| Audience | Who will read the result |
| Deadline and format | Dashboard, memo, or both |

## 2. KPI tree

Start from the outcome metric and split it into drivers.

```text
Outcome
├── Driver 1
│   ├── Sub-driver
│   └── Sub-driver
└── Driver 2
```

For each KPI, record the definition, grain, filters and exclusions. Two people should be able to calculate the same number from the definition alone.

## 3. Data dictionary

| Field | Meaning | Grain | Type | Known issues |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Record row counts, duplicate keys, missing keys and control totals before cleaning.

## 4. SQL and Power Query steps

1. Load the source files without editing them.
2. Standardise types, text and codes.
3. Apply the agreed exclusions.
4. Join only after checking key uniqueness.
5. Aggregate to the reporting grain.
6. Reconcile row counts and totals to the source.

Write the SQL or Power Query steps so another person can refresh them.

## 5. Dashboard wireframe

```text
+--------------------------------------------------+
| Title | period | filters | refresh date          |
+--------------------------------------------------+
| KPI | KPI | KPI | KPI                            |
+-------------------------+------------------------+
| Trend chart             | Driver breakdown       |
+-------------------------+------------------------+
| Recommendation and caveat                        |
+--------------------------------------------------+
```

Use the [dashboard build checklist](DASHBOARD-BUILD-CHECKLIST.md) before sharing.

## 6. Recommendations memo

1. **Answer:** what changed, by how much, and over which period.
2. **Drivers:** the segments that explain most of the change.
3. **Action:** what the stakeholder should do next.
4. **Caveat:** what the data cannot show.

## Completion checklist

- [ ] The business question and decision are written down.
- [ ] KPI definitions include grain and exclusions.
- [ ] Control totals reconcile.
- [ ] The dashboard answers the business question.
- [ ] The memo separates findings from assumptions.

---

# Worked mini-example: December order decline

This example uses the monthly orders files already in this repo: [Orders_2025-10.csv](Orders_2025-10.csv), [Orders_2025-11.csv](Orders_2025-11.csv) and [Orders_2025-12.csv](Orders_2025-12.csv). The figures below were calculated with pandas and checked in DuckDB. They match the control totals in [case study 1](BUSINESS-ANALYTICS-CASE-STUDIES.md#case-study-1-why-did-orders-drop-in-december).

## 1. Stakeholder brief

| Item | Mini-example |
| --- | --- |
| Stakeholder | Operations lead for the internal ordering team |
| Decision | Where to investigate the December decline |
| Business question | Why did non-cancelled order revenue fall in December 2025? |
| Time period | December 2025 compared with November 2025 |
| Audience | Operations lead and category owners |
| Format | One-page dashboard and a short memo |

## 2. KPI tree

```text
Revenue
├── Orders
│   └── Orders by region and category
└── Average order value
    └── Order size by category
```

| KPI | Definition |
| --- | --- |
| Revenue | Sum of `OrderTotal` where `Status` is not `Cancelled` |
| Orders | Distinct non-cancelled `OrderID` |
| Average order value | Revenue divided by orders |
| Region | `E`, `C` and `W` mapped to East, Central and West; blank region kept as Unknown |

## 3. Data dictionary

| Field | Meaning | Grain | Type | Known issues |
| --- | --- | --- | --- | --- |
| OrderID | Order identifier | One row per order | Text | Unique across the three files |
| OrderDate | Order date | Order | Date | October to December 2025 |
| Status | Order status | Order | Text | Cancelled orders are excluded from revenue |
| Region | Sales region | Order | Text | Abbreviations and blanks |
| ProductCategory | Product category | Order | Text | Used for driver analysis |
| OrderTotal | Order value | Order | Number | Control total includes cancelled orders |

| Check | Result |
| --- | ---: |
| Raw rows | 196 |
| Unique orders | 196 |
| Cancelled orders | 11 |
| Non-cancelled orders | 185 |
| All-row OrderTotal | 46,663.38 |
| Non-cancelled revenue | 44,469.51 |

## 4. SQL and Power Query steps

Power Query:

1. Combine the three monthly CSV files from a folder, excluding duplicate downloads whose names contain `(1)`.
2. Set data types and standardise region codes.
3. Keep a cancelled flag rather than deleting cancelled rows before the control-total check.
4. Load the cleaned table for PivotTables or the Data Model.

SQL used to check the monthly result:

```sql
SELECT DATE_TRUNC('month', CAST(OrderDate AS DATE)) AS month,
       COUNT(DISTINCT OrderID) AS orders,
       ROUND(SUM(OrderTotal), 2) AS revenue,
       ROUND(SUM(OrderTotal) / COUNT(DISTINCT OrderID), 2) AS aov
FROM orders
WHERE Status <> 'Cancelled'
GROUP BY 1
ORDER BY 1;
```

| Month | Orders | Revenue | AOV |
| --- | ---: | ---: | ---: |
| October 2025 | 65 | 15,201.32 | 233.87 |
| November 2025 | 64 | 18,307.33 | 286.05 |
| December 2025 | 56 | 10,960.86 | 195.73 |

Region revenue, after standardising abbreviations:

| Region | November | December | Change |
| --- | ---: | ---: | ---: |
| Central | 6,979.70 | 1,728.08 | -5,251.62 |
| East | 6,140.38 | 5,128.96 | -1,011.42 |
| West | 4,848.64 | 3,515.11 | -1,333.53 |
| Unknown | 338.61 | 588.71 | 250.10 |
| Total | 18,307.33 | 10,960.86 | -7,346.47 |

## 5. Dashboard wireframe

```text
+--------------------------------------------------+
| December order decline | Nov vs Dec | refresh    |
+--------------------------------------------------+
| Revenue 10,960.86 | Orders 56 | AOV 195.73       |
+-------------------------+------------------------+
| Monthly revenue         | Change by region       |
+-------------------------+------------------------+
| Central explains most of the decline.            |
+--------------------------------------------------+
```

## 6. Recommendations memo

1. **Answer:** Non-cancelled revenue fell from 18,307.33 in November to 10,960.86 in December, a decrease of 7,346.47, or 40.1%.
2. **Drivers:** Central revenue fell by 5,251.62, more than the other regions. Orders fell from 64 to 56, and AOV fell from 286.05 to 195.73, so smaller orders explain more of the decline than fewer orders.
3. **Action:** Review Central orders and the categories that fell most, starting with Paper & Printing, Cleaning and Software, before changing prices or staffing.
4. **Caveat:** Only three months are available, so this is a month-over-month comparison, not evidence of a seasonal pattern. Blank regions remain in Unknown.

Related: [industry upskilling roadmap](INDUSTRY-UPSKILLING-ROADMAP.md), [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md), [Power Query recipe book](POWER-QUERY-RECIPES.md).
