# E-Commerce Sales & Logistics Analytics

## Business Problem
Top-line e-commerce revenue often masks operational margin leaks in fulfillment and reverse logistics. This project analyzes 1,000 transactional records ($1.35M gross revenue) using MySQL and MS Excel to evaluate category mix, regional performance, and return rates.

## Tech Stack
* **Database:** MySQL
* **Visualization & Reporting:** Microsoft Excel (Pivot Tables, Dashboard)

## Project Files
* `realistic_e_commerce_sales_data.csv` : Raw dataset containing 1,000 transaction and shipping records.
* `ecom_sales_data_cleaning.sql` : MySQL scripts aggregating revenue by category, region, month, customer, and shipping status.
* `Ecom_sales_data_analysis.xlsx` : Excel workbook with raw data, summary tables, and dashboard.

## Key Business Insights
1. **Category Concentration:** **Electronics** drove **89.2% ($1.20M)** of total gross revenue, making high-ticket fulfillment reliability critical to overall margins.
2. **Regional Performance:** Revenue is evenly distributed across four regions, led by **East ($330K)**, followed closely by **North ($325K)**, **West ($323K)**, and **South ($301K)** (with 50 unattributed records).
3. **Fulfillment & Margin Leakage:** Among orders with tracked shipping statuses, **32.4% (308 orders / $415.6K)** were marked `Returned`. High return volume in Electronics directly erodes net margin via reverse logistics costs.

## Strategic Recommendation
Because the current dataset does not capture return reason codes, the highest-leverage next step is instrumenting mandatory return-reason tracking at checkout/support to separate product defects from transit damage and sizing/expectation mismatches.
