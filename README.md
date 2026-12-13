# Retail Sales Performance Dashboard

**Where is the store growing, and where are discounts eroding profit?**

An interactive 3-page Power BI dashboard built on the Superstore sales dataset (orders from 2014 to 2017). It uses a star schema, DAX time-intelligence measures, and slicers synced across all pages.

## Screenshots

| Executive Overview | Regional Analysis | Product Performance |
|---|---|---|
| ![Executive Overview](images/page1-executive-overview.png) | ![Regional Analysis](images/page2-regional-analysis.png) | ![Product Performance](images/page3-product-performance.png) |

*All screenshots are filtered to 2017.*

## Business questions

1. How are sales and profit performing, and how do they compare with last year?
2. Which regions and states drive profit, and where are margins weakest?
3. Which sub-categories lose money, and how do discounts relate to that?

## Key findings (2017)

- **Overall:** sales of $733,215, profit of $93,439, a 12.7% profit margin, and 20.4% sales growth versus 2016.
- **Regions:** West leads with $43,809 profit at a 17.5% margin. Central has the lowest margin at 5.1%, even though its sales ($147,098) are higher than South's ($122,906).
- **Loss-making sub-categories:** Tables (-$8,141), Machines (-$2,869), Supplies (-$955) and Bookcases (-$584).
- **Discounts:** Tables, Machines and Bookcases sit at roughly 20-30% average discount. Supplies also loses money but at a low discount, so its loss is not discount-driven.

## Dashboard pages

**1. Executive Overview**
KPI cards (Total Sales, YoY Growth %, Profit Margin %, Total Profit), Sales vs Last Year line chart, Profit by Category bar chart, and a year-to-date cumulative sales area chart.

**2. Regional Analysis**
Treemap of sales by state colored by profit margin, Top 10 states by profit, and a drill-down matrix (Region, State, City).

**3. Product Performance**
Top 5 products by sales, a scatter chart of average discount versus profit by sub-category, and a sub-category table with negative profit highlighted.

## Data model

A star schema built in Power Query from the flat Superstore CSV:

| Table | Type | Key |
|---|---|---|
| `Fact_Sales` | Fact | Order ID, Order Date, Customer ID, Product ID, Postal Code |
| `Dim_Customer` | Dimension | Customer ID |
| `Dim_Product` | Dimension | Product ID |
| `Dim_Region` | Dimension | Postal Code |
| `Dim_Date` | Dimension (DAX calendar table) | Date |

All relationships are one-to-many, single direction. `Dim_Date` is marked as the date table.

## DAX measures

| Measure | Purpose |
|---|---|
| `Total Sales`, `Total Profit` | Base totals |
| `Profit Margin %` | Profit divided by sales |
| `Total Orders` | Distinct count of orders |
| `Avg Discount %` | Average discount rate |
| `YTD Sales` | Year-to-date sales |
| `LY Sales` | Same period last year |
| `YoY Growth %` | Growth versus last year |
| `Running Total Sales` | Cumulative sales |
| `Product Sales Rank`, `Top 5 Products` | Product ranking |

Measures live in a dedicated `_Measures` table.

## Tools

Power BI Desktop, Power Query, DAX

## Repository contents

```
├── Retail_Sales_Dashboard.pbix
├── README.md
└── images/
    ├── page1-executive-overview.png
    ├── page2-regional-analysis.png
    └── page3-product-performance.png
```

## How to open

1. Download `Retail_Sales_Dashboard.pbix`.
2. Open it in Power BI Desktop (free).
3. Use the page tabs at the top right and the Year, Region and Segment slicers.

## Data source

Superstore Sales dataset (public sample data from Kaggle).

## Author

**Mohamed Bashier**, entry-level Data Analyst
LinkedIn: https://www.linkedin.com/in/mohamedbashirh-dabirbi
