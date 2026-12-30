# Restaurant Orders Analysis Using Python

## Project Overview

This project focuses on analysing restaurant order data to understand sales performance, revenue trends, menu item popularity, and ordering patterns.

The goal was to take raw transaction data, prepare it for analysis, and identify meaningful business insights that could help a restaurant make better operational and sales-related decisions.

## Business Objectives

The analysis was carried out to answer a few important business questions:

- How is the restaurant performing in terms of orders and revenue?
- Which food categories generate the highest revenue?
- Which menu items are the most popular and which generate the most revenue?
- How do sales patterns change across months, weekdays, and hours?
- Does menu item pricing have any noticeable relationship with sales volume?

## Tools and Technologies

The project was completed using Python and the following libraries:

- **Python** – Main programming language for analysis.
- **Pandas** – Data cleaning, manipulation, and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Creating charts and visualisations.
- **Jupyter Notebook** – Writing and executing the analysis.

## Dataset Overview

The project uses two datasets:

- **Menu Items:** Contains information about menu items, their categories, and prices.
- **Order Details:** Contains individual restaurant order transactions.

The datasets were combined to create a single dataset for analysis. The analysis covers the period from January 1, 2023, to March 31, 2023.

## Data Cleaning and Preparation

Before starting the analysis, I examined both datasets to understand their structure and identify potential data quality issues.

The preparation process included checking missing values and duplicate records, investigating missing item IDs, correcting data types, validating unique identifiers, and checking relationships between the two datasets.

After validating the data, I merged the datasets to create the final analysis-ready dataset.

## Key Business Findings

The analysis covered 5,343 orders and 12,097 items sold, generating total revenue of **$159,217.90**, with an average order value of **$29.80**.

Some of the key findings were:

- **Category performance:** Italian food generated the highest revenue, contributing 31.07% of total revenue. Asian food recorded the highest number of items sold.
- **Menu item performance:** Hamburger was the best-selling item, with 622 units sold. Korean Beef Bowl generated the highest revenue among individual menu items.
- **Monthly trends:** March recorded the highest monthly revenue during the analysis period.
- **Hourly trends:** 12 PM recorded the highest order volume and revenue.
- **Pricing analysis:** The correlation between menu item price and sales volume was approximately -0.090, indicating a very weak negative linear relationship.

These findings highlight differences in category performance, menu item popularity, and ordering patterns throughout the analysis period.

## Business Recommendations

Based on the observed trends, the restaurant could consider:

- Monitoring inventory levels for frequently ordered menu items.
- Reviewing promotional opportunities for high-revenue menu items.
- Planning staffing and operations around peak ordering hours.
- Investigating lower-performing categories to identify opportunities for improvement.

These recommendations are exploratory and would benefit from further validation using longer-term sales and cost data.

## Project Limitations

There are a few limitations to consider when interpreting the findings:

- The analysis covers only three months of transaction data.
- Customer-level information is not available, so individual customer behaviour cannot be analysed.
- Cost and expense information is unavailable, which means profitability cannot be calculated.
- The price-sales correlation is based on only 32 unique menu items and does not establish a causal relationship.
- Records with missing item IDs were investigated and preserved separately but excluded from item-level analysis.

## Project Files

- `Restaurant_Orders_Analysis_recovered.ipynb` – Jupyter Notebook containing the complete data cleaning process, exploratory analysis, visualisations, and business insights.
- `README.md` – Project documentation.

## Conclusion

This project provided an opportunity to work through the complete data analysis process, from understanding and preparing raw datasets to exploring trends and communicating business findings.

The analysis demonstrates how Python can be used to turn restaurant transaction data into useful insights about sales performance, menu popularity, and ordering patterns.
