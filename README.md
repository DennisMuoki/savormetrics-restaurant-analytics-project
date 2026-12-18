# SavorMetrics Restaurant Analytics Project

[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Power Query](https://img.shields.io/badge/Preparation-Power%20Query-742774)](https://support.microsoft.com/excel)
[![Power Pivot](https://img.shields.io/badge/Modeling-Power%20Pivot-217346)](https://support.microsoft.com/excel)
[![DAX](https://img.shields.io/badge/Measures-DAX-0b7285)](https://learn.microsoft.com/dax/)
[![Dashboard](https://img.shields.io/badge/Deliverable-Interactive%20dashboard-c05621)](#dashboard)

An end-to-end restaurant analytics project using MySQL, Excel Power Query, Power Pivot, DAX, PivotTables, charts, and slicers to examine revenue, gross food margin, channel performance, menu items, servers, and daily demand.

The project covers eight weeks of restaurant transactions from March to April:

- **450 orders**
- **887 order lines**
- **1,191 covers**
- **20 menu items**
- **8 servers**

This repository is based on [“What’s Really on the Menu? Turning 450 Restaurant Orders into Business Insights”](https://medium.com/@infolinkmuoki/whats-really-on-the-menu-turning-450-restaurant-orders-into-business-insights-b67971f8a8ad), written by [Dennis Muoki](https://medium.com/@infolinkmuoki).

> **Accuracy note:** The source article publishes the workflow, screenshots, and documented results, but it does not publish the original Excel workbook or complete row-level dataset. The included Excel file is a documentation companion containing only information explicitly published in the article.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## [![Project overview](https://img.shields.io/badge/01-Project%20overview-c05621)](#project-overview)

SavorMetrics turns restaurant operations data into a single-screen interactive decision tool. The workflow starts in the relational MySQL database `savormetrics_db`, continues through Excel Power Query and Power Pivot, and ends with an interactive dashboard.

The model was built to replace guesswork with evidence around menu pricing, shift scheduling, channel promotions, course performance, gross food margin, and daily demand.

![SavorMetrics project overview](Images/01-project-overview.jpeg)

*Project overview screenshot from the source article.*

## [![Objectives](https://img.shields.io/badge/02-Objectives-c05621)](#objectives)

The analysis was structured around five business questions:

- Which courses and individual menu items generate the highest revenue and gross profit?
- How do Dine-In, Takeaway, and Delivery compare in order volume, guest covers, and sales?
- How did April perform against March across equivalent days of the month from 1 through 31?
- How are revenue and order volumes distributed across the eight-person front-of-house team?
- What is the average order value across 450 orders and 1,191 guests?

## [![Dataset](https://img.shields.io/badge/03-Dataset-c05621)](#dataset)

The dataset is stored in the MySQL database `savormetrics_db` and contains four connected tables.

| Table | Rows | Documented contents |
|---|---:|---|
| `menu_items` | 20 | Spring menu catalogue across Main, Drink, Starter, and Dessert, with selling price and unit food cost |
| `orders` | 450 | Order timestamp, service channel, table number, covers, and assigned server ID |
| `order_lines` | 887 | Item-level quantity, unit price, unit cost, line revenue, and line margin |
| `servers` | 8 | Front-of-house server ID, full name, and hire details |

The relational chain connects `servers` to `orders`, while `orders` and `menu_items` connect into `order_lines`.

![MySQL Workbench dataset](Images/02-dataset-workbench.jpeg)

*MySQL Workbench screenshot showing the four source tables.*

## [![Data cleaning](https://img.shields.io/badge/04-Data%20cleaning-c05621)](#data-cleaning)

Data preparation and validation were completed before dashboard construction.

### MySQL integrity checks

The documented MySQL checks included:

- **Row-count verification:** Confirmed 20 menu items, 887 order lines, 450 orders, and 8 servers after importing the SQL dump.
- **Duplicate detection:** Grouped each table by primary key `id` with `HAVING COUNT(*) > 1`; no duplicate records were identified.
- **NULL checks:** Verified that prices, costs, and server IDs were present.
- **Referential checks:** Verified there were no orphaned foreign keys that could distort joins or drop records.

![MySQL data validation](Images/03-data-validation.png)

*Data validation screenshot from the source article.*

### Power Query shaping

The four tables were connected to Excel through Power Query and prepared for modeling:

- Converted `id`, `order_id`, `item_id`, `server_id`, and `table_no` to **Text** so keys would not be accidentally aggregated.
- Typed price, cost, revenue, and margin fields as **Currency**.
- Verified date and time formats for `ordered_at`.
- Standardised `Channel` labels: `Dine_In`, `Takeaway`, and `Delivery`.
- Standardised `Course` labels: `Main`, `Drink`, `Starter`, and `Dessert`.
- Created a **Day-of-Month** field from `DAY([ordered_at])` for values 1 through 31.
- Loaded the cleaned tables directly into the Power Pivot Data Model.

![Power Query modeling](Images/04-power-query-modeling.png)

*Power Query shaping and modeling screenshot from the source article.*

## [![Analysis](https://img.shields.io/badge/05-Analysis-c05621)](#analysis)

SQL exploratory queries established ground-truth figures before the Excel dashboard was built.

### Menu and course structure

The 20 dishes were grouped into four courses. Mains carried the highest ticket prices, including **Sirloin Steak at $27.00**. Drinks delivered the highest percentage margin.

### Channel breakdown

The documented channel results were:

| Channel | Orders | Covers | Revenue |
|---|---:|---:|---:|
| Dine-In | 322 | 866 | $10,075.00 |
| Takeaway | 78 | 192 | $2,362.00 |
| Delivery | 50 | 133 | $1,481.50 |

### Month-over-month revenue

March generated **$6,208.50** and April generated **$7,710.00**, a documented **24.2% increase**.

### Server and item rankings

The analysis joined `orders`, `order_lines`, `menu_items`, and `servers` to rank revenue per server and identify top margin contributors such as **Margherita Pizza** and **Grilled Salmon**.

![SQL exploration](Images/05-sql-exploration.png)

*SQL exploration screenshot from the source article.*

## [![Pivot Tables](https://img.shields.io/badge/06-Pivot%20Tables-c05621)](#pivot-tables)

Power Pivot relationships were created for:

- `order_lines` → `orders`
- `order_lines` → `menu_items`
- `orders` → `servers`

The analytical layer used explicit DAX measures for:

- Total Revenue: **$13,918.50**
- Total Margin: **$9,556.15**
- Orders: **450**
- Covers: **1,191**
- Average Order Value: **$30.93**

A modeling issue was identified during KPI auditing: summing covers after joining order lines inflates the guest count because the cover value repeats for every dish in an order. The corrected measure sums covers at the `orders` grain and restores the true total of 1,191 covers.

Six dedicated PivotTables powered the KPI cards and dashboard visuals. Every chart was reconciled to the SQL total revenue of **$13,918.50**.

![Power Pivot and PivotTables](Images/06-pivottables-dax.png)

*Power Pivot, DAX, and PivotTables screenshot from the source article.*

## [![Dashboard](https://img.shields.io/badge/07-Dashboard-c05621)](#dashboard)

The SavorMetrics dashboard uses a single widescreen canvas with a light background, deep charcoal or black primary bars, and warm burnt-orange accents.

### Navigation and slicers

The left rail contains SavorMetrics branding, navigation for **Overview**, **Summary**, and **Analysis**, plus synchronized slicers for:

- **Channel**
- **Course**
- **Ordered_at (Month)**

### KPI strip

Five headline cards show:

- Total Revenue: **$13,918.50**
- Total Margin: **$9,556.15**
- Orders: **450**
- Covers: **1,191**
- Average Order Value: **$30.93**

### Five analytical visuals

1. Revenue by Course — column chart
2. Revenue by Channel Mix — donut chart
3. Daily Revenue Change, March vs. April — dual-line chart on a 1–31 day axis
4. Revenue by Server — sorted horizontal bar chart
5. Top 10 Items by Margin — sorted horizontal bar chart

![SavorMetrics dashboard](Images/07-dashboard-overview.png)

*SavorMetrics dashboard overview from the source article.*

![Dashboard analysis view](Images/08-dashboard-analysis.png)

*Dashboard analysis view from the source article.*

![Dashboard detail](Images/09-dashboard-detail.png)

*Dashboard detail from the source article.*

## [![Key insights](https://img.shields.io/badge/08-Key%20insights-c05621)](#key-insights)

### Overall performance

| Metric | Documented result |
|---|---:|
| Total revenue | $13,918.50 |
| Gross food margin | $9,556.15 |
| Gross food margin rate | 68.7% |
| Orders | 450 |
| Covers | 1,191 |
| Average order value | $30.93 |
| March revenue | $6,208.50 |
| April revenue | $7,710.00 |
| Month-over-month change | 24.2% increase |

### Channel mix

Dine-In generated **$10,075.00**, or **72.4%** of total revenue, across 322 orders and 866 covers. Takeaway generated **$2,362.00**, or **17.0%**, from 78 orders and 192 covers, with **$12.30 per guest**. Delivery generated **$1,481.50**, or **10.6%**, across 50 orders.

The documented spend per guest was $12.30 for Takeaway, $11.63 per cover for Dine-In, and $11.14 per cover for Delivery.

### Course performance

| Course | Revenue | Share or margin detail |
|---|---:|---|
| Main | $8,890.50 | 63.9% of total revenue |
| Drink | $1,995.50 | Approximately 80% food margin |
| Starter | $1,907.50 | — |
| Dessert | $1,125.00 | — |

Mains drove the largest share of top-line sales, while Drinks delivered the highest margin rate.

### Daily demand

April reached daily peaks above **$570–$630**, notably on days 19 and 26. March peaked around day 22 at approximately **$525** and fell below **$100** on several days.

### Menu items and servers

**Margherita Pizza** led the documented item ranking with **$2,002.00 revenue** and **$1,417.00 margin**. Grilled Salmon generated **$1,774.50 revenue**, and Beef Burger generated **$1,530.00 revenue**.

Revenue across the eight servers ranged from **$1,903.00** for Wilson Doyle and **$1,865.00** for Barbara Windler-Huel to **$1,274.00** for Mrs. Edith Frami V. The documented spread between top and bottom revenue generators was **49%**.

## [![Recommendations](https://img.shields.io/badge/09-Recommendations-c05621)](#recommendations)

The source documentation gives five practical recommendations:

1. **Bundle high-margin drinks and starters with mains.** Use drink pairings or starter bundles to lift average order value above $30.93 while using the approximately 80% drink margin.
2. **Feature high-margin mains.** Highlight Margherita Pizza, Beef Burger, and Mushroom Risotto in menu positions and delivery apps, while reviewing portioning or supplier pricing for lower-margin proteins such as Grilled Salmon and Sirloin Steak.
3. **Smooth out low-volume days.** Use the 1–31 daily trend and weekday patterns to target quiet-day promotions without discounting peak weekend traffic.
4. **Expand Takeaway capacity.** Streamline pickup ordering because Takeaway delivers the highest documented spend per cover without occupying dining-room tables.
5. **Pair server coaching with peak scheduling.** Schedule top-performing servers during high-traffic windows and share upselling habits around drinks and desserts to narrow the 49% revenue gap.

## [![Tools used](https://img.shields.io/badge/10-Tools%20used-c05621)](#tools-used)

- MySQL
- Excel Power Query
- Excel Power Pivot
- DAX
- PivotTables
- Excel charts
- Excel slicers
- Relational data modeling
- KPI and dashboard design
- GitHub portfolio documentation

## [![Repository contents](https://img.shields.io/badge/11-Repository%20contents-c05621)](#repository-contents)

```text
.
├── Images/
│   ├── 01-project-overview.jpeg
│   ├── 02-dataset-workbench.jpeg
│   ├── 03-data-validation.png
│   ├── 04-power-query-modeling.png
│   ├── 05-sql-exploration.png
│   ├── 06-pivottables-dax.png
│   ├── 07-dashboard-overview.png
│   ├── 08-dashboard-analysis.png
│   └── 09-dashboard-detail.png
├── SavorMetrics_Restaurant_Analytics_Project.xlsx
├── ATTRIBUTION.md
└── README.md
```

The Excel companion contains documentation sheets for the published KPIs, channel breakdown, course revenue, menu-item findings, server findings, dataset structure, data-preparation process, PivotTable model, dashboard design, and recommendations. It does not recreate unpublished row-level transactions.

## [![Conclusion](https://img.shields.io/badge/12-Conclusion-c05621)](#conclusion)

SavorMetrics demonstrates how a relational restaurant dataset can move from MySQL validation through Power Query shaping, Power Pivot modeling, DAX measures, PivotTables, charts, and slicers into a single decision-focused dashboard.

The project’s documented results show why revenue alone is not enough. Mains drive top-line sales, Drinks carry the strongest margin rate, Takeaway has the highest spend per cover, and server performance varies across the team. The model also shows why aggregation grain matters when calculating covers from order-line data.

The project includes an important limitation: gross food margin is revenue minus food cost. It does not include labor, rent, packaging, or third-party delivery commissions. The eight-week March–April observation window is also too short to confirm annual seasonality.

## [![Source documentation](https://img.shields.io/badge/Source-documentation-8b5cf6)](#source-documentation)

- [Original Medium article](https://medium.com/@infolinkmuoki/whats-really-on-the-menu-turning-450-restaurant-orders-into-business-insights-b67971f8a8ad)
- [Dennis Muoki on Medium](https://medium.com/@infolinkmuoki)

The screenshots in `Images/` were downloaded from the image URLs embedded in the original article. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the exact source mapping.
