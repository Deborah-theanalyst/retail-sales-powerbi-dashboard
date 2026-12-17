# Retail Sales Dashboard (Power BI)

My first Power BI project: an interactive retail sales dashboard built from a practice dataset of four related tables.

> **Note:** The data is made-up practice data, so the numbers are not real business results.

![Dashboard screenshot](Dashboard%20screenshot.png)

## Project goal

Answer one question: **where do sales and profit come from, and how do they change over time?**

## Dataset

The file `Retail_Sales_Practice.xlsx` has four tables:

| Table | What it holds |
|---|---|
| Sales | Orders, dates, products, stores, customers, quantity, discount rate |
| Products | Product name, category, unit cost, unit price |
| Stores | Store name and region |
| Customers | Customer type (Retail, Wholesale, Member) |

The Sales table had deliberate errors to practise cleaning: duplicate orders, blank values, messy text and numbers stored as text.

## What I did

### 1. Cleaned the data (Power Query)
- Removed 8 duplicate orders (608 rows down to 600)
- Trimmed spaces and changed store IDs to uppercase
- Fixed data types (dates, whole numbers, decimals)
- Replaced blank discounts with 0
- Removed rows with a blank quantity

### 2. Built the data model
- Connected the tables in a **star schema**, with Sales in the centre
- Used one-to-many relationships on ProductID, StoreID and CustomerID

### 3. Wrote the calculations (DAX)

Calculated columns:

```
Revenue = Sales[Quantity] * RELATED(Products[UnitPrice]) * (1 - Sales[DiscountRate])
Cost = Sales[Quantity] * RELATED(Products[UnitCost])
```

Measures:

```
Total Revenue = SUM(Sales[Revenue])
Total Cost = SUM(Sales[Cost])
Total Profit = [Total Revenue] - [Total Cost]
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])
Total Quantity = SUM(Sales[Quantity])
```

### 4. Built the dashboard
- KPI cards: revenue, cost, profit, margin and quantity
- Revenue by store (column chart)
- Revenue by category (bar chart)
- Monthly revenue by year (line chart)
- Slicers for Region and Year
- Custom layout, colours and exact visual positions

## Key insights (practice data)

- Total revenue was **22.11K**, cost **16.84K** and profit **5.28K**, a margin of **23.85%**.
- **Central** was the top store, bringing in about 30% of revenue.
- **Food** was the top-earning category.
- Monthly revenue moved up and down in both years, with no single clear trend.
- The 2026 data stops in November, so comparing December across years would be unfair.

## Tools used

- Power BI Desktop
- Power Query
- DAX
- Excel

## What I learned

- Clean data and a good model make everything that follows easier.
- Always check why a chart looks the way it does, such as December looking low only because it had one year of data.
- A calculated column and `SUMX` can give the same result in different ways.

## Next steps

- Rebuild revenue with `SUMX` and add Average Order Value with `AVERAGEX`
- Add a date table and year-over-year growth
- Add a second page with top products and a customer type breakdown

## Files

| File | Description |
|---|---|
| `Retail_Sales_Dashboard.pbix` | The Power BI report |
| `Retail_Sales_Practice.xlsx` | The practice dataset |
| `dashboard.png` | Screenshot of the dashboard |
