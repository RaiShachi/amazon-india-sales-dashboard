# Amazon India Sales Dashboard

## Project Overview

This project presents an interactive Excel dashboard developed to analyze Amazon India sales performance.

The dashboard helps users understand overall sales and profitability, product and category performance, order statuses, payment methods, fulfilment methods, and geographical sales distribution.

The project uses Microsoft Excel, PivotTables, PivotCharts, slicers, and calculated KPIs to transform raw sales data into meaningful business insights.

## Project Objectives

- Analyze total sales, profit, orders, and units sold.
- Identify top-performing product categories and products.
- Understand order delivery, return, and cancellation patterns.
- Compare payment and fulfilment methods.
- Analyze sales and profit across different states.
- Provide an interactive dashboard to support business decisions.

## Dataset Description

The project uses an Amazon India sales dataset containing 10,000 sales records.

The dataset includes the following information:

- **Order Details:** Order ID and Order Date.
- **Product Details:** Product Category and Product Name.
- **Sales Details:** Quantity, Unit Price, Discount Percentage, Total Sales, and Profit.
- **Transaction Details:** Payment Method and Fulfilment Method.
- **Order Information:** Order Status.
- **Geographical Information:** Shipping State.

**Data Period:** January 2024 – August 2026.

## Data Cleaning and Preprocessing

The following preprocessing steps were performed using Microsoft Excel:

1. Converted the Order Date column from text format into a proper date format.
2. Converted the dataset into an Excel Table for easier data management.
3. Checked for duplicate records and duplicate Order IDs.
4. Checked for missing or blank values.
5. Validated numerical columns, including quantity, sales, profit, and discount percentage.
6. Verified that discount values were within the expected range.
7. Preserved the original dataset separately and performed analysis using a working copy.

## Key Performance Indicators (KPIs)

The dashboard uses the following KPIs to measure business performance:

| KPI | Definition |
|---|---|
| Total Sales | Sum of revenue generated from all orders. |
| Total Profit | Sum of profit earned from all orders. |
| Total Orders | Total number of unique orders. |
| Units Sold | Total quantity of products sold. |
| Average Order Value (AOV) | Total Sales divided by Total Orders. |
| Profit Margin (%) | (Total Profit / Total Sales) × 100. |
| Return Rate (%) | (Returned Orders / Total Orders) × 100. |
| Cancellation Rate (%) | (Cancelled Orders / Total Orders) × 100. |

These KPIs help evaluate revenue, profitability, customer order activity, and order-related losses.

## Dashboard Preview

![Amazon India Sales Dashboard](Amazon_Sales_Dashboard.png)

## Key Findings & Business Insights

Based on the analysis of 10,000 Amazon India sales records:

1. **Strong Revenue Performance:** The business generated total sales of ₹15.58 crore with a total profit of approximately ₹3.32 crore.
2. **Profitability:** The overall profit margin is 21.29%, indicating that the business generated approximately ₹21.29 in profit for every ₹100 in sales.
3. **Order Volume:** A total of 10,000 orders were recorded, with 24,926 units sold.
4. **Average Order Value:** The average order value (AOV) is ₹15,578.99, representing the average sales value per order.
5. **Order Issues:** The return rate is 4.85%, while the cancellation rate is 5.00%. Together, these indicate opportunities to improve order fulfilment and reduce revenue loss.

## Business Recommendations

1. **Reduce Returns and Cancellations:** Investigate categories and products with higher return and cancellation rates to identify recurring issues and improve product descriptions and fulfilment processes.
2. **Improve Product Performance:** Focus on high-performing products and categories while reviewing underperforming products to improve sales and profitability.
3. **Optimize Payment and Fulfilment:** Compare payment and fulfilment methods to identify patterns in sales and profitability, and improve operational efficiency.

## Dashboard Usage Instructions

The dashboard is designed to be interactive and easy to use.

1. Open the `Amazon_Sales_Dashboard.xlsx` file in Microsoft Excel.
2. Navigate to the Dashboard worksheet.
3. View the KPI cards to understand overall sales and business performance.
4. Use the available slicers to filter data by:
   - Product Category
   - Order Status
   - Payment Method
   - Fulfilment Method
   - Shipping State
5. Observe how the KPI cards and charts update based on the selected filters.
6. Use the charts to compare sales, profit, product performance, order statuses, and geographical performance.
7. Clear the slicer filters to return to the overall dataset view.

## Tools and Technologies Used

- **Microsoft Excel:** Data cleaning, preprocessing, calculations, and dashboard development.
- **Excel Tables:** Structured data management.
- **PivotTables:** Data summarization and analysis.
- **PivotCharts:** Visual representation of business performance.
- **Excel Slicers:** Interactive filtering of dashboard data.
- **GitHub:** Project documentation and version control.

## Project Limitations

- The analysis is based on the provided dataset and may not represent the complete real-world sales performance of Amazon India.
- The dashboard reflects historical data and does not provide real-time sales updates.
- The analysis depends on the accuracy and completeness of the source dataset.
- The dashboard is designed for Microsoft Excel; some interactive features may not work as expected in other spreadsheet applications.
- The project focuses on descriptive analysis and does not include predictive sales forecasting.
