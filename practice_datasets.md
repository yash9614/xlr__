# Additional Practice Datasets (from yash9614/dapz)

The practice files in this repo are good for learning each skill, but most are small. This page points to larger, more realistic files in [yash9614/dapz](https://github.com/yash9614/dapz), a collection of Maven Analytics course materials, so you can practise Power Query append/merge, PivotTables on real volume, and a multi-table Data Model.

**How to use these files**

- The files are **linked, not copied**, so this repo stays small. Open a link, click **Download raw file**, and save it into a local `practice/dapz/` folder. Keep the downloaded originals unchanged and work on copies.
- Row counts are data rows (excluding the header row). Sizes are the file sizes on GitHub.
- Column names below were read from the actual files. Use them exactly, including spaces and capitals.
- These extras are optional. They are mapped to tracker days, but their checkboxes are not counted in the tracker's progress table.

Related pages: [Excel Tracker](excel_tracker.md) · [Production Workbook Checklist](production_workbook_checklist.md) · [README](README.md)

---

## Ranked overview

| Rank | Dataset | Size | Rows × columns | Best for | Tracker days |
| --- | --- | --- | --- | --- | --- |
| 1 | [FoodMart CSV files](#1-foodmart-csv-files-star-schema) (8 files) | 7 KB – 6.2 MB each | 269,720 transaction rows + 5 lookup tables + returns | Power Query append, From Folder, merges, star schema, Power Pivot and DAX | 18, 19, 21, 23 |
| 2 | [NYCCollisions.xlsx](#2-nyccollisionsxlsx-large-pivottable-practice) | 24.1 MB | 238,421 × 18 | Large PivotTables, date grouping, PivotCharts, performance | 11, 12, 24 |
| 3 | [PivotTable Case Studies](#3-pivottable-case-studies-workbook) | 30.5 MB (+51.6 MB completed) | 10 datasets, 237 to 129,971 rows | PivotTable drills across many domains, with worked solutions | 11, 12, 25 |
| 4 | [LAXFlights.xlsx](#4-laxflightsxlsx-lookups-and-pivottables) | 0.47 MB | Flights 4,985 × 15; Airports 76 × 10 | XLOOKUP between sheets, merges, PivotTables, delays and cancellations | 9, 11, 12, 18 |
| 5 | [FoodMart-Data-Model-COMPLETE.xlsx](#5-foodmart-data-model-complete-reference-workbook) | 4.5 MB | Completed model with PivotTables | Checking your own FoodMart model and measures | 21 |
| 6 | [Sales opportunities, world development, restaurant checks](#6-more-modern-excel-foundations-workbooks) | 21 KB – 0.64 MB | 267 to 8,800 rows | PivotTable reports, funnels, charts | 11–13 |
| 7 | [Maven Roasters (Advanced DAX) CSVs](#7-maven-roasters-advanced-dax-data-files) | 0.5 KB – 45.6 MB | Sales by Store 907,841 × 13 | Stretch: large Data Model, time intelligence | After Day 25 |
| 8 | [Data Prep & EDA course files](#8-data-prep--eda-course-files) | small | e.g. Book sales 13–19 rows per month | Small append/merge drills, cleaning concepts | 17, 18 |

---

## 1. FoodMart CSV files (star schema)

Folder: [foodmartcsvfiles](https://github.com/yash9614/dapz/tree/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles)

| File | Size | Rows × columns | Grain | Key columns |
| --- | --- | --- | --- | --- |
| [FoodMart-Transactions-1997.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/FoodMart-Transactions-1997.csv) | 2.9 MB | 86,837 × 6 | One product line per transaction (1 Jan – 30 Dec 1997) | `transaction_date`, `stock_date`, `product_id`, `customer_id`, `store_id`, `quantity` |
| [FoodMart-Transactions-1998.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/FoodMart-Transactions-1998.csv) | 6.2 MB | 182,883 × 6 | Same columns (1 Jan – 30 Dec 1998) | same as above |
| [FoodMart-Returns-1997-1998.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/FoodMart-Returns-1997-1998.csv) | 134 KB | 7,087 × 4 | One returned product per store and day | `return_date`, `product_id`, `store_id`, `quantity` |
| [Product-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Product-Lookup.csv) | 103 KB | 1,560 × 9 | One product | `product_id`, `product_brand`, `product_name`, `product_sku`, `product_retail_price`, `product_cost`, `product_weight`, `recyclable`, `low_fat` |
| [Customer-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Customer-Lookup.csv) | 1.6 MB | 10,281 × 20 | One customer | `customer_id`, `first_name`, `last_name`, `customer_city`, `customer_state_province`, `customer_country`, `birthdate`, `yearly_income`, `member_card`, … |
| [Store-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Store-Lookup.csv) | 2.9 KB | 24 × 13 | One store | `store_id`, `region_id`, `store_type`, `store_name`, `store_city`, `store_state`, `store_country`, `total_sqft`, … |
| [Region-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Region-Lookup.csv) | 2.8 KB | 109 × 3 | One region | `region_id`, `sales_district`, `sales_region` |
| [Calendar-Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/foodmartcsvfiles/Calendar-Lookup.csv) | 7.3 KB | 730 × 1 | One day (1 Jan 1997 – 31 Dec 1998) | `date` |

Together these files form a **star schema**: `Transactions` is the fact table, and Product, Customer, Store and Calendar are dimensions. `Region` is reached through `Store` (`Store-Lookup[region_id]` → `Region-Lookup[region_id]`), which makes it a snowflake. Every `product_id`, `customer_id` and `store_id` in the transaction files matches a lookup row, so merges should have no unmatched keys. The transaction files have **no price or revenue column**; revenue is `quantity` × `product_retail_price` from the product lookup.

**Drills**

- **Day 18 (append / From Folder):** put the two transaction files in one folder and combine them with From Folder (or append them as two queries). Expect 86,837 + 182,883 = **269,720** rows and a total `quantity` of **833,489**.
- **Day 18 (merge):** merge the combined transactions with `Product-Lookup` on `product_id` (Left Outer), expand `product_retail_price` and `product_cost`, and add `Revenue = quantity × product_retail_price`. Expected total revenue: **1,764,546.44** (1997: 565,238.13; 1998: 1,199,308.31).
- **Day 19 (parameters):** replace the hardcoded folder path with a folder-path parameter, then point it at a moved copy of the folder and refresh.
- **Day 21 (Power Pivot / DAX):** load all tables to the Data Model and build the relationships. Worked measures are in [Day 21 of the tracker](excel_tracker.md#day-21--foodmart-power-pivot-and-dax-extension).
- **Day 23 (capstone alternative):** build a FoodMart report end to end: folder import, merges, Data Model, PivotTable dashboard and Checks sheet.

> The `powe_Bi/mavenmarketcsvfiles` folder in dapz (`MavenMarket_*.csv`) holds **byte-identical copies** of these eight FoodMart files under different names. Use either folder, not both.

## 2. NYCCollisions.xlsx (large PivotTable practice)

- File: [NYCCollisions.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/NYCCollisions.xlsx) (24.1 MB), sheet *Data*: **238,421 × 18**.
- Columns: `Collision ID`, `Date`, `Time`, `Borough`, `Street Name`, `Cross Street`, `Latitude`, `Longitude`, `Contributing Factor`, `Vehicle Type`, `Persons Injured`, `Persons Killed`, `Pedestrians Injured`, `Pedestrians Killed`, `Cyclists Injured`, `Cyclists Killed`, `Motorists Injured`, `Motorists Killed`.
- Grain: one collision (`Collision ID` is unique). Dates run from 1 Jan 2021 to 9 Apr 2023. `Borough` is blank on 7,197 rows, which is useful for practising how blanks appear in PivotTables.
- Completed version: [NYCCollisions_COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/Completed%20Workbooks/NYCCollisions_COMPLETE.xlsx) (41.5 MB) adds *Seasonality*, *Heatmap* and *Causes* PivotTable sheets.

**Drills**

- **Day 11:** PivotTable of collisions by `Borough`, grouped by year and month of `Date`; show collisions as % of column total.
- **Day 12:** PivotChart of monthly collisions, a slicer for `Borough`, and a timeline for `Date`; sum `Persons Injured` by `Contributing Factor` and rank the top 10.
- **Day 24:** compare file size and refresh time when the data is loaded to a worksheet Table vs the Data Model.

## 3. PivotTable Case Studies workbook

- File: [PivotTable+Case+Studies.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Data%20Analysis%20with%20Excel%20Pivot%20Tables/PivotTable%2BCase%2BStudies.xlsx) (30.5 MB), with 10 datasets on separate sheets. Completed version with a PivotTable sheet per case: [PivotTable+Case+Studies_COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Data%20Analysis%20with%20Excel%20Pivot%20Tables/PivotTable%2BCase%2BStudies_COMPLETE.xlsx) (51.6 MB).

| Sheet | Rows × columns | Good for |
| --- | --- | --- |
| U.S. Voters (2012) | 255 × 6 | % of total, ratios of summed columns |
| San Francisco Salaries | 24,285 × 7 | Grouping pay bands, averages by job title and year |
| Shark Attack Records | 5,292 × 14 | Counts by country, activity; date grouping |
| Stock Market Data | 29,440 × 7 | Date grouping by month/quarter, filters on `Symbol` |
| Baseball Team Stats | 624 × 29 | Many numeric fields, league/division breakdowns |
| San Diego Burrito Ratings | 237 × 16 | Averages of rating columns |
| Daily Weather Conditions | 363 × 7 | Min/max/average by month |
| Spartan Race Facebook Posts | 393 × 11 | Counts by post type, hour of post |
| Apple App Data | 7,197 × 14 | Grouping prices, counts by genre |
| Wine Tasting Scores | 129,971 × 13 | Large-volume PivotTable, average points by country/variety |

**Drills:** Days 11–12, pick two or three sheets and build the PivotTable yourself before opening the COMPLETE workbook. **Day 25:** use an unused sheet as an unseen timed case.

## 4. LAXFlights.xlsx (lookups and PivotTables)

- File: [LAXFlights.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/LAXFlights.xlsx) (0.47 MB).
  - *Flights*: **4,985 × 15**: `Date`, `Flight`, `Airline`, `Origin`, `Destination`, `Scheduled Departure`, `Departure`, `Departure Delay`, `Length (min)`, `Distance`, `Scheduled Arrival`, `Arrival`, `Arrival Delay`, `Cancelled`, `Cancellation Reason`. All flights in 2015, 12 airlines, 53 cancelled.
  - *Airports*: **76 × 10**: `IATA Code`, `Airport Name`, `Address`, `City`, `State`, `Zip Code`, `Year Opened`, `Contact Email`, `First Name`, `Last Name`. Every `Destination` code is in `IATA Code`.
  - *2016 Forecasts*: a small formatted layout sheet.
- Completed version: [LAXFlights_COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/Completed%20Workbooks/LAXFlights_COMPLETE.xlsx).

**Drills**

- **Day 9:** XLOOKUP `Destination` into *Airports* to bring back `City` and `State`.
- **Day 18:** do the same with a Power Query merge and compare.
- **Days 11–12:** PivotTable of flights and average `Departure Delay` by `Airline`; cancelled flights by `Cancellation Reason`; group `Date` by month.

## 5. FoodMart-Data-Model-COMPLETE (reference workbook)

- File: [FoodMart-Data-Model-COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Business%20Intelligence%20w%20Power%20Query%20%26%20DAX/FoodMart-Data-Model-COMPLETE.xlsx) (4.5 MB). A completed Power Query + Data Model workbook built from the FoodMart CSVs. Its queries combine the transaction files with **From Folder**, and its PivotTable sheets (*Pivot*, *RANKX*, *Time Intelligence*, *Price Threshold*, *Age Threshold*) use measures such as Total Quantity, Total Transactions, Total Revenue, Total Cost and Profit.
- The queries point to the course author's own folder (`C:\Users\Chris\Desktop\FoodMart Data\`), so a refresh on your machine will fail until you change the source paths. That is itself a good **Day 19** exercise in why file-path parameters matter.
- Use it to compare with your own Day 21 model after you have tried building it.

## 6. More Modern Excel Foundations workbooks

| File | Size | Sheets and size | Good for |
| --- | --- | --- | --- |
| [SalesOpportunities.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/SalesOpportunities.xlsx) | 0.64 MB | *Sheet1* 8,800 × 15 (`Opportunity ID`, `Sales Agent`, `Sales Manager`, `Region`, `Product`, `Deal Stage`, `Deal Won`, `Close Date`, `Close Value`, …) | PivotTable reports by agent/region, win rates, funnels ([completed](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/Completed%20Workbooks/SalesOpportunities_COMPLETE.xlsx)) |
| [WorldDevelopment.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/WorldDevelopment.xlsx) | 0.29 MB | *Sheet1* 4,004 × 8 (`Country Name`, `Year`, `Life Expectancy`, `Population`, `GDP`, …) | Charts from PivotTables, scatterplots ([completed](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/Completed%20Workbooks/WorldDevelopment_COMPLETE.xlsx)) |
| [RestaurantChecks.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/RestaurantChecks.xlsx) | 21 KB | *Sheet1* 267 × 9 (`Date`, `Day`, `Time`, `Party Size`, `Total Bill`, `Tip %`, `Cash`, `Server`) | Small, quick PivotTable and chart warm-up ([completed](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Learn%20Modern%20Excel%20for%20Data%20Analysis/Microsoft%2BExcel%2BFoundations/Completed%20Workbooks/RestaurantChecks_COMPLETE.xlsx)) |
| [IMDb+Movie+Database.xlsx](https://github.com/yash9614/dapz/blob/main/Microsoft%20Excel%20Data%20Analysis%20with%20Excel%20Pivot%20Tables/IMDb%2BMovie%2BDatabase.xlsx) | 0.47 MB | *IMDb Movie Database* 3,725 × 18 | PivotTables on movie genre, year, revenue |

## 7. Maven Roasters Advanced DAX data files

Folder: [Advanced DAX Data Files](https://github.com/yash9614/dapz/tree/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files). A second star schema from a Power BI course; the modelling and DAX ideas carry over to Power Pivot.

| File | Size | Rows × columns |
| --- | --- | --- |
| [Sales by Store.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Sales%20by%20Store.csv) | 45.6 MB | 907,841 × 13 (`transaction_id`, `transaction_date`, `store_id`, `staff_id`, `customer_id`, `product_id`, `quantity_sold`, `unit_price`, …) |
| [Food Inventory.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Food%20Inventory.csv) | 0.89 MB | 27,649 × 6 |
| [Customer Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Customer%20Lookup.csv) | 177 KB | 2,251 × 9 |
| [Product Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Product%20Lookup.csv) | 10.6 KB | 86 × 14 (has a trailing empty column) |
| [Product Lookup (Updated).csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Product%20Lookup%20%28Updated%29.csv) | 10.6 KB | 87 × 13 |
| [Calendar.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Calendar.csv) | 53 KB | 850 × 10 |
| [4-5-4 Calendar.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/4-5-4%20Calendar.csv) | 64 KB | 1,092 × 12 (fiscal 4-5-4 calendar) |
| [Employee Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Employee%20Lookup.csv) | 2.5 KB | 55 × 6 |
| [Store Lookup.csv](https://github.com/yash9614/dapz/blob/main/Microsoft%20Power%20BI%20Desktop%20Advanced%20DAX%20for%20Data%20Analysis/Advanced%20DAX%20Data%20Files/Store%20Lookup.csv) | 0.5 KB | 4 × 11 |

**Stretch use (after Day 25):** load `Sales by Store` to the Data Model only (907k rows is too big to work with comfortably on a sheet), relate it to the lookups and calendar, and practise time-intelligence measures. `Product Lookup.csv` and `Product Lookup (Updated).csv` are a nice pair for testing what happens when a dimension gains a row.

## 8. Data Prep & EDA course files

From the Maven *Data Science in Python – Data Prep & EDA* course. The files are small, but a few suit Excel drills:

- [Book_Sales_April.xlsx](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Data/Book_Sales_April.xlsx) (13 rows), [Book_Sales_May.xlsx](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Data/Book_Sales_May.xlsx) (18 rows), [Book_Sales_June.xlsx](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Data/Book_Sales_June.xlsx) (19 rows): same 9 columns (`Purchase ID`, `Customer ID`, `Book`, `Audience`, `Genre`, `Price`, `Book Rating`, `Purchase Location`, `Purchase Date`). A small From Folder append drill if you want something lighter than FoodMart.
- The cleaning and EDA notebooks (missing data, inconsistent text, duplicates, outliers, group by, concat and merge) describe the same checks you do in Power Query and on a Checks sheet. Useful background if you also work in pandas; not needed for the Excel track.

---

## Recommended practice projects from faizanxmulla

The [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md) and the [industry upskilling roadmap](INDUSTRY-UPSKILLING-ROADMAP.md) already use ideas from [faizanxmulla's repositories](https://github.com/faizanxmulla?tab=repositories). This section adds the datasets behind those projects as practice material, with tasks written for this repo. The files are linked, not copied. Download them into a local practice folder and work on copies.

His `excel-portfolio` and `tableau-portfolio` repositories contain only a license and a title, so there is no Excel or Tableau workbook of his to practise on. The useful material is the Power BI projects and the small datasets in his SQL portfolio.

| # | Practice project | Data | Size | Best for | License of the source repo |
| --- | --- | --- | --- | --- | --- |
| 1 | Food delivery orders across several tables | [Zomato Analytics data folder](https://github.com/faizanxmulla/Zomato-Analytics/tree/main/data) | orders 150,281 rows; restaurants 148,540; users 100,000; food 371,560 | Power Query merges, missing keys, multi-table model, large PivotTables | GPL-2.0 |
| 2 | Supermarket invoice review | [WalmartSalesData.csv](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/walmart-sales-analysis/dataset/WalmartSalesData.csv) | 1,000 × 17 | Reconciliation checks, monthly trend, branch by product line | MIT |
| 3 | Restaurant ratings with a cuisine lookup | [restaurant ratings datasets](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/restaurant-ratings-analysis/datasets) | ratings 1,161; cuisines 112; restaurants 130 | Merge cardinality, unmatched lookups | MIT |
| 4 | Survey cleaning before a dashboard | [Different_food_choices.csv](https://github.com/faizanxmulla/power-bi-portfolio/blob/main/DVD%20-%20Flavor%20Fusion/dataset/Different_food_choices.csv) | 125 × 61 | Wide survey data, missing values, coded answers | MIT |
| 5 | Store purchase survey | [Student Survey.xls](https://github.com/faizanxmulla/power-bi-portfolio/blob/main/Mini-Projects/Student%20Survey/Student%20Survey.xls) | 754 × 16 | Category spend, KPI cards, filters | MIT |
| 6 | Hospital KPI definitions | [hospital data folder](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis/tree/main/data) | encounters about 7.6 MB; procedures about 8.7 MB | KPI definitions, calendar table, payer mix | GPL-3.0 |

### 1. Food delivery orders across several tables

Files: [orders.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/orders.xlsx), [restaurant.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/restaurant.xlsx), [users.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/users.xlsx), [food.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/food.xlsx), [orders_type.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/orders_type.xlsx) and [menu.xlsx](https://github.com/faizanxmulla/Zomato-Analytics/blob/main/data/menu.xlsx). The repository README is only a title, so the notes below come from reading the files. The files are large (menu.xlsx is about 38 MB), so use Power Query rather than loading everything onto worksheets.

What is in the files, checked on 2 Jan 2027:

- `orders`: 150,281 rows, 4 Oct 2017 to 26 Jun 2020, all in INR. `r_id` is blank on 1,617 rows, 1,609 orders have `sales_amount` of 0, and 2 orders have a negative `sales_amount`. `OrderId` is unique.
- `restaurant`: 148,540 rows, all in India. `rating` is the text `--` on 87,013 rows, and many `cuisine` values list several cuisines separated by commas.
- Every non-blank `user_id` in orders matches `users`. 1,618 orders have an `r_id` that is blank or not in `restaurant`.

Tasks:

1. Load `orders`, `users` and `restaurant` with Power Query. Set types explicitly, and turn `--` ratings into nulls instead of leaving text in a numeric column.
2. Merge orders to restaurants and to users as left joins. Record the row count before and after each merge, and confirm it stays at 150,281.
3. Build a Checks sheet: orders with no restaurant, zero and negative amounts, and restaurants with no rating. Decide and write down whether zero-amount orders count as orders.
4. Load the tables to the Data Model and add a calendar table. Report sales amount and order count by year, city and cuisine, keeping unmatched orders visible as "Unknown restaurant".
5. Write five sentences: what changed over the period, which cities or cuisines drive it, and what the missing restaurant keys could mean.

Done when the merged order count equals the source count, the checks sheet explains every excluded or flagged row, and the dashboard totals match a PivotTable built from the same cleaned orders.

### 2. Supermarket invoice review

The project README describes a different dataset (the Kaggle Walmart store-sales competition). The CSV itself is supermarket invoices from three branches between 1 Jan and 30 Mar 2019, with no missing values and unique invoice IDs.

Tasks:

1. Import the CSV and check that `Total` equals unit price × quantity × 1.05 on every row.
2. Build a monthly summary of invoices and revenue, with the change from the previous month. The revenue figures to match are January 116,291.87, February 97,219.37 and March 109,455.51, and the file total is 322,966.75.
3. Make a product line by branch matrix of revenue, then check that its grand total equals the file total.
4. Compare member and normal customers on average rating and revenue per invoice, by branch.

Done when all three totals reconcile and you can explain the February dip without claiming a seasonal pattern from three months.

### 3. Restaurant ratings with a cuisine lookup

Tasks:

1. Load `ratings`, `restaurant_cuisines` and `restaurants` into Power Query.
2. Merge ratings with cuisines and compare row counts. The ratings table has 1,161 rows; a left merge with cuisines gives 1,331, because some restaurants have more than one cuisine.
3. Count restaurants with no cuisine: 35 of 130.
4. Produce average overall rating by cuisine only after deciding how to treat restaurants with several cuisines, and state that choice.

Done when you can explain why the row count grew and show a version of the table that keeps one row per rating.

### 4. Survey cleaning before a dashboard

The Flavor Fusion dataset has 125 responses and 61 columns, with 149 missing values. Some questions are stored both as free text and as coded columns, and one coded column name is repeated with a `.1` suffix.

Tasks:

1. Profile missing values by column and decide which columns are usable.
2. Check the repeated coded column against the original before dropping either.
3. Summarise responses by gender, diet and exercise habits, keeping missing answers visible.
4. Compare your cleaned table with the cleaning choices in the project's notebook, which fills missing numeric values with the mode. Say whether that is reasonable for each column.

### 5. Store purchase survey

Despite the file name, the sheet records store purchases: 754 rows and 16 columns, including store location, store setting, age, product category amounts, items purchased and total amount, with no missing values.

Tasks:

1. Check that the category amounts add up to `Total Amount of Purchases` and that the category item counts add up to `Number of Items Purchased`.
2. Summarise spend by store setting and location with a PivotTable.
3. Build a one-page view with KPI cards for total spend, purchases and average basket value, plus slicers for store setting and location.

### 6. Hospital KPI definitions

Use this together with [case study 2](BUSINESS-ANALYTICS-CASE-STUDIES.md#case-study-2-a-healthcare-kpi-definition-and-readmission-report). The data is synthetic.

Tasks:

1. Write definitions for admissions, readmissions, length of stay and cost per encounter before calculating them.
2. Build encounter, patient and payer tables with a calendar table.
3. Report the KPIs by payer and encounter type, and list any encounter that cannot be classified.
4. Write the caveats: synthetic data, and definitions that would need agreement from stakeholders.

---

## Analyst case and dashboard briefs

These briefs turn three faizanxmulla projects into practice you can do in Excel, Power Query and Power BI. The briefs are written for this repo. The source repositories are linked for comparison after your own attempt, and nothing from them is copied. Fischer Morrow and the hospital project are GPL-3.0, so use them as references only. Files stay linked, not committed.

| # | Brief | Source | Level | What it practises |
| --- | --- | --- | --- | --- |
| 7 | Retail analyst case: checks, cleaning, business questions, dashboard | [Fischer Morrow Market Analytics](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics) (GPL-3.0) | Medium | Data-quality checks, KPI definitions, year-over-year comparison, executive summary |
| 8 | Power BI dashboard practice | [power-bi-portfolio](https://github.com/faizanxmulla/power-bi-portfolio) (MIT): Flavor Fusion and Student Survey | Easy–Medium | Star schema, measures, page layout, slicers |
| 9 | Hospital KPI design | [Massachusetts General Hospital KPI Analysis](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis) (GPL-3.0) | Medium | KPI definitions, denominators, readmission logic, caveats |

### 7. Retail analyst case

The source project analyses an electronics retailer with four tables: orders, customers, geo_lookup and order_status. The README says the tables hold 108,127 records in total. The data files are not in that repository, so use the monthly orders files in this repo, or the FoodMart files in [Additional Practice Datasets](#1-foodmart-csv-files-star-schema), and follow the same sequence.

1. **Checks before analysis.** Count rows, missing values, duplicate order IDs, orders whose customer or status key does not match a lookup table, and the date range. Write each result down.
2. **Cleaning log.** List every standardisation you apply, such as inconsistent product names or currency codes, and the number of rows affected.
3. **KPI definitions.** Define revenue, order volume and average order value, including whether cancelled or zero-price orders count. The source README notes 115 orders with a price of 0 and 97 orders with missing or nonsensical country codes, and says both were retained.
4. **Business questions.** Answer a short set: monthly revenue and orders with year-over-year change, revenue by product and category, member versus non-member revenue, and revenue by region.
5. **Dashboard and write-up.** Build a one-page dashboard, then write an executive summary as answer, evidence, action and caveat.

Done when the checks are recorded, the KPI definitions are written before the charts, and the summary can be read without opening the workbook.

Review point: the source README lists "Within each region, what is the most popular product?" twice, as questions 4 and 11, and its quality-check link is empty. When you review a portfolio project, check that the question list and links are complete.

### 8. Power BI dashboard practice

Use the survey files already listed above: [Different_food_choices.csv](https://github.com/faizanxmulla/power-bi-portfolio/blob/main/DVD%20-%20Flavor%20Fusion/dataset/Different_food_choices.csv) for Flavor Fusion and [Student Survey.xls](https://github.com/faizanxmulla/power-bi-portfolio/blob/main/Mini-Projects/Student%20Survey/Student%20Survey.xls) for the store purchase survey.

1. Load one file in Power BI Desktop and set data types. For the food-choice survey, decide column by column how to treat the 149 missing values instead of filling every numeric column with its mode.
2. Create measures for response count, average spend or score, and share of responses, rather than relying only on implicit sums.
3. Build two pages: an overview with KPI cards and slicers, and a detail page. Add navigation between them.
4. Check that slicers filter the measures you expect, and that totals match a PivotTable built from the same cleaned data.
5. Write three findings, each with the filter context it depends on.

Done when measures, not calculated columns, drive the cards, the page totals reconcile, and each finding names its filters.

### 9. Hospital KPI design

Data: [hospital data folder](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis/tree/main/data). The encounters file has 27,891 rows and 974 patients. Encounter classes are ambulatory 12,537, outpatient 6,300, urgent care 3,666, emergency 2,322, wellness 1,931 and inpatient 1,135. The data is synthetic.

1. Write a KPI definition sheet before calculating anything: admissions, 30-day readmissions, length of stay, cost per encounter and insurance coverage. For each, state the numerator, denominator, time window and exclusions.
2. Decide whether length of stay is measured for inpatient encounters only or for all encounters, and label the result with that choice. The source README gives both an average per visit and an average for admitted patients, and its caveats say length of stay includes only inpatient admissions.
3. Define a readmission as a later inpatient encounter for the same patient within 30 days of discharge, and state whether the reason for the visit must match.
4. Report the KPIs by payer and encounter class, and show encounters that cannot be classified.
5. Write stakeholder questions and caveats, including that the data is synthetic.

Done when every KPI on the dashboard has a definition with a denominator, and a second person could reproduce the numbers from the definition sheet.

---

## Not recommended for this Excel track

- **MavenMarket CSVs** (`powe_Bi/mavenmarketcsvfiles`): duplicates of the FoodMart files.
- **AdventureWorks raw data** (`powe_Bi/AdventureWorks+Raw+Data`): only macOS `._` metadata files (176–276 bytes) are committed; the CSVs themselves are missing.
- **Power BI files** (`.pbix`) and **course PDFs**: useful for Power BI study, but they can't be opened in Excel or are course slides. Nothing here is copied into this repo.
- **NLP, unsupervised learning and ML demo files**: built for machine learning in Python, not Excel analysis.
- **Demo vs COMPLETE workbook pairs** in the Advanced Formulas course: extra formula practice, but they overlap with the Excel 101–103 files already in this repo.
