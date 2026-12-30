# Restaurant Orders Analysis Using Python

## Project Overview

This project focuses on analysing restaurant order data using Python to understand sales performance, revenue trends, menu item performance and ordering patterns.

The objective is to transform raw restaurant transaction data into meaningful business insights that can support data-driven decision-making.

## Business Objectives

- Analyse overall restaurant sales and revenue.
- Identify the highest-performing food categories.
- Identify top-selling and highest-revenue menu items.
- Examine monthly, weekday and hourly sales trends.
- Understand category performance across different time periods.
- Explore the relationship between menu item prices and sales volume.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset Overview

The project uses two datasets:

1. Menu Items – contains menu item details, categories and prices.
2. Order Details – contains restaurant order transaction records.

The analysis covers January 1, 2023 to March 31, 2023.

## Data Cleaning & Preparation

- Checked missing values and duplicate records.
- Investigated missing item IDs.
- Corrected date, time and numeric data types.
- Validated unique identifiers and relationships between datasets.
- Merged the datasets to prepare the final analysis dataset.

## Key Business Findings

- Total orders: 5,343
- Total items sold: 12,097
- Total revenue: $159,217.90
- Average Order Value: $29.80
- Italian was the highest revenue-generating category, contributing 31.07% of total revenue.
- Hamburger was the highest-selling menu item, with 622 units sold.
- March recorded the highest monthly revenue.
- 12 PM recorded the highest order volume and revenue.
- Price and sales volume showed a very weak negative correlation of -0.090.

## Project Limitations

- The dataset covers only three months.
- Customer-level information is unavailable.
- Cost and expense information is unavailable, so profitability cannot be calculated.
- The price-sales correlation is based on only 32 unique menu items.
- Missing item ID records were preserved separately and excluded from item-level analysis.

## Project Files

- `Restaurant_Orders_Analysis.ipynb` – Jupyter Notebook containing data cleaning, analysis, visualizations and business insights.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates the use of Python for data cleaning, exploratory data analysis, data visualization and business insight generation. It highlights how transaction data can help identify sales patterns and support restaurant business decisions.
