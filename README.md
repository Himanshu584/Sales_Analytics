# E-Commerce Sales Analytics | Power BI Dashboard

## Project Overview

E-Commerce Sales Analytics is an interactive Power BI project developed to analyse e-commerce sales performance and operational activities using 2022 order data.

The project transforms raw transactional data into meaningful business insights through data cleaning, DAX calculations, KPI development, and interactive visualisations.

The dashboard provides a consolidated view of revenue performance, product category trends, order activity, fulfilment methods, cancellations, and returns.

## Project Objectives

- Analyse overall sales and revenue performance.
- Monitor key business metrics such as total revenue, orders, and average order value.
- Identify top-performing product categories.
- Understand sales trends across months and weekdays.
- Analyse fulfilment methods and shipping service levels.
- Monitor order statuses, cancellations, and returns.
- Present actionable insights through an interactive dashboard.

## Dataset Overview

The project uses an e-commerce sales dataset containing transactional records from 2022.

| Attribute              | Details                 |
| ---------------------- | ----------------------- |
| Original Records       | 128,949                 |
| Records After Cleaning | 128,943                 |
| Distinct Order IDs     | 120,352                 |
| Retained Columns       | 22                      |
| Date Range             | 31 March – 29 June 2022 |

**Key dataset fields include:**

- Order ID and Order Date
- Product Category and Product Details
- Amount and Quantity
- Order Status
- Fulfilment Method
- Shipping Service Level
- Customer Location Details

## Data Preparation & Cleaning

Data preparation was performed before developing the dashboard to improve data quality and analytical accuracy.

Key steps included:

1. Examining the dataset structure and identifying data quality issues.
2. Removing 6 duplicate records.
3. Handling missing values in the Amount column using median imputation.
4. Correcting data types for date, numeric, and categorical fields.
5. Retaining cancelled orders for operational analysis.
6. Creating a dedicated date table for time-based analysis.
7. Establishing the necessary data model and relationships.

**Important calculation approach:** Cancelled orders were retained in the dataset but excluded from revenue and related sales calculations. This ensures that financial performance metrics are not inflated by cancelled transactions.

## Dashboard Structure

The report consists of three interactive pages.

### 1. Executive Overview

Provides a high-level summary of business performance through key performance indicators and sales trends.

Key metrics and analysis:

- Total Revenue
- Total Orders
- Average Order Value (AOV)
- Total Quantity Sold
- Cancellation Rate
- Monthly Revenue Trends
- Order Trends
- Weekday Performance

### 2. Sales & Product Analysis

Focuses on product and category-level sales performance.

Key analysis:

- Revenue by Product Category
- Top-Performing Categories
- Product-Level Performance
- Category Contribution to Revenue
- Comparative Sales Analysis

### 3. Operations & Fulfilment Analysis

Provides insights into order processing and operational performance.

Key analysis:

- Amazon vs. Merchant Fulfilment
- Expedited vs. Standard Shipping
- Monthly Orders by Fulfilment Type
- Order Status Distribution
- Cancellation Analysis
- Return Analysis

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](https://github.com/Himanshu584/Sales_Analytics/blob/main/dashboard_images/Executive_overview_dashboard.png)

### 2. Sales & Product Analysis
![Sales & Product Analysis](https://github.com/Himanshu584/Sales_Analytics/blob/main/dashboard_images/Sales_%26_Product_analysis_dashboard.png)

### 3. Operations & Fulfilment Analysis
![Operations & Fulfilment Analysis](https://github.com/Himanshu584/Sales_Analytics/blob/main/dashboard_images/Operations_%26_Fulfilment_analysis_dashboard.png)

## Key Findings

The analysis highlighted several important observations:

- Total revenue was approximately **₹71.79 million**.
- The dataset contained **120,352 distinct orders**.
- Average Order Value was approximately **₹695.90**.
- The cancellation rate was approximately **14.29%**.
- The **Set** category was the highest revenue contributor, followed by **Kurta** and **Western Dress**.
- **Maharashtra, Karnataka, and Telangana** were among the leading states by revenue.

## Business Recommendations

Based on the findings, the following actions could support better business performance:

1. **Inventory Planning:** Prioritise inventory planning for high-revenue product categories.
2. **Cancellation Monitoring:** Investigate the reasons behind cancellations and identify opportunities to reduce them.
3. **Regional Strategy:** Monitor performance across leading states to support regional sales planning.
4. **Fulfilment Performance:** Regularly evaluate fulfilment methods and shipping service levels.
5. **Continuous Monitoring:** Track sales, returns, and operational KPIs through regular dashboard reviews.

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualisation
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures, calculated metrics, and KPI development
- **Data Modelling** – Relationships and date table implementation

## Skills Demonstrated

- Data Cleaning & Transformation
- Exploratory Data Analysis
- Data Modelling
- DAX Measures & Calculations
- KPI Development
- Business Intelligence
- Data Visualisation
- Business Insights & Recommendations

## Project Deliverables

- Power BI interactive dashboard (`.pbix`)
- Project presentation

## Conclusion

This project demonstrates how raw e-commerce transactional data can be transformed into an interactive business intelligence solution.

By combining data preparation, analytical calculations, and visual storytelling, the dashboard provides a structured way to monitor sales performance, understand product trends, and evaluate operational activities.

The project also highlights the importance of accurate KPI definitions and data validation when building reliable business dashboards.

---

**Project:** E-Commerce Sales Analytics
**Developed by:** Himanshu Sharma
**Tool:** Microsoft Power BI
