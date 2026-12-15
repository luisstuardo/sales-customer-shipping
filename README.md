# Superstore Sales, Customers & Shipping

This Power BI report explores where a US superstore earns its profit, how often customers reorder, and how long orders take to ship across regions and shipping methods.

[Download the Power BI report](./Sales%20Customer%20Shipping%20%26%20Returns.pbix)

## Report pages

| Page | What you can explore |
| --- | --- |
| **Sales Performance** | Sales, profit, margin, and order volume. Track sales and profit by month, compare regions and product categories, and use the city tooltip for a regional breakdown. |
| **Customer Analysis** | Unique customers, repeat customers, and average order value. Find the top 10 customers by total profit and compare profit by segment. The segment tooltip adds customer counts and sales. |
| **Shipping & Returns** | Average days to ship, returned orders, and return rate. Compare shipping times by region and ship mode in the matrix. |

## Dashboard previews

### Sales Performance

![Sales Performance dashboard with sales and profit KPIs, monthly trends, and breakdowns by region and category](assets/sales-performance.png)

### Customer Analysis

![Customer Analysis dashboard filtered to 2023–2024, showing customer KPIs, the top 10 customers by profit, and profit by segment](assets/customer-analysis.png)

### Shipping & Returns

![Shipping and Returns dashboard for 2023–2026, showing the return rate and average days to ship by region and ship mode](assets/shipping-and-returns.png)

## Key findings

- **Sales** — Across the full period, West led regional sales at **$739.81K**. Technology accounted for **36.1% of sales** and **50.1% of profit**.
- **Customers** — With the year filter set to **2023–2024**, **581 of 736 customers (78.9%)** placed at least two orders. Consumer led segment profit at **$53.78K**, or **47.29%** of total profit for that period.
- **Shipping** — Across **2023–2026**, orders took **3.96 days** to ship on average, and **296 orders (5.79%)** were marked as returned. Regional averages ranged from **3.94 to 4.00 days**. By ship mode, the average ranged from **0.05 days for Same Day** to **4.99 days for Standard Class**.

## Data preparation and measures

The source is [Superstore Sales by Abiodun Onadeji on Kaggle](https://www.kaggle.com/datasets/abiodunonadeji/united-state-superstore-sales), listed as **CC0: Public Domain**.

The Power BI model contains three tables. `Orders` stores order lines, `People` maps regions to their managers, and `Returns` flags returned orders by `Order ID`. In Power Query, the first row becomes the column headers and data types are assigned before loading. The order lines are preserved so sales and profit can be summed at the original level of detail.

| DAX metric | Definition |
| --- | --- |
| **Total Orders** | Count of distinct `Order ID` values in the current filter context. |
| **Profit Margin** | Total profit divided by total sales. |
| **Average Order Value** | Total sales divided by distinct orders. |
| **Repeat Customers** | Customers with at least two distinct orders in the selected period. |
| **Average Days to Ship** | Average calendar days from order date to ship date, with one result per order. For orders with multiple ship dates in the current view, the calculation uses the latest visible ship date. |
| **Return Rate** | Distinct visible orders marked as returned, divided by total distinct visible orders. |

**How to read the returns chart** — A returned order can contain products from multiple categories, so it can count in several bars. Each bar counts returned orders containing that category. Adding the bars can exceed the total number of returned orders.

## Open the report

1. Download the `.pbix` file and open it in **Power BI Desktop**.
2. Use the report tabs and filters to explore the saved report. Hover over the regional bars or the profit-by-segment chart for more detail.
3. To refresh the data, download the source workbook from Kaggle and update the source file path in Power Query if it points to a different local folder.
