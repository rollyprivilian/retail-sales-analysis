# Retail Sales Analysis

## Project Overview

This project focuses on analyzing retail sales data using Python and Microsoft Excel. The analysis aims to identify sales performance patterns, evaluate product and category contributions, examine geographical sales distribution, and understand product return patterns.

The project demonstrates a data analysis workflow, starting from data cleaning and preparation to exploratory data analysis (EDA), business insights, and recommendations.

## Project Objectives

- Analyze monthly sales performance and identify sales fluctuations.
- Identify the highest-contributing product categories.
- Evaluate sales distribution across different cities.
- Identify products with the highest sales and return values.
- Develop actionable business recommendations based on analytical findings.

## Dataset Description

The dataset contains 25,000 retail transaction records with 12 columns, covering the period from January 2021 to June 2026.

The dataset includes information such as:

- Order date
- Customer city
- Store code
- Product SKU
- Product category
- Quantity
- Unit price
- Discounts
- Tax amount
- Amount paid
- Transaction type (SALE and RETURN)

**Note:** The dataset is synthetic and is used for portfolio and analytical practice purposes.

## Tools & Technologies

- **Python:** Data processing and analysis.
- **Pandas:** Data cleaning, transformation, and aggregation.
- **Matplotlib:** Data visualization.
- **Microsoft Excel:** Data presentation and reporting.
- **Google Colab:** Python development environment.

## Data Processing

The data preparation process included:

1. Inspecting dataset structure and data types.
2. Checking missing values and duplicate records.
3. Examining unusual values and transaction patterns.
4. Converting date columns into appropriate datetime formats.
5. Separating sales and return transactions for further analysis.

## Exploratory Data Analysis (EDA)

The analysis covered the following areas:

- Monthly sales trends.
- Sales performance by product category.
- Sales distribution by city.
- Top-performing products based on sales value.
- Return values by product category.
- Return values by individual product.

## Key Findings

1. **Sales concentration:** Electronics contributed approximately 78.4% of total sales value, indicating a high concentration of revenue in one product category.

2. **Product performance:** SKU-E101 and SKU-E102 were the two highest-contributing products in terms of sales value.

3. **Geographical distribution:** Sales values across the eight cities were relatively close, with Boston recording the highest total sales value and Chicago the lowest.

4. **Monthly performance:** Monthly sales fluctuated throughout the observation period. No consistent upward or downward trend was identified.

5. **Product returns:** Electronics recorded the highest absolute return value. However, absolute return values alone do not establish that the category has the highest return rate.

## Business Recommendations

Based on the findings, the following recommendations are proposed:

- Monitor inventory availability and sales performance of the two leading products, SKU-E101 and SKU-E102.
- Evaluate product return patterns using return ratios and investigate the underlying reasons for returns.
- Assess city-level performance using additional indicators, such as transaction volume, average transaction value, and profit margin, before making marketing allocation decisions.
- Compare monthly sales fluctuations with promotional activities, pricing changes, and inventory availability.
- Incorporate cost of goods sold and operating expenses in future analyses to evaluate business profitability.

## Limitations

- The dataset is synthetic and does not represent actual business transactions.
- Customer-level and transaction-level identifiers are not available.
- Product costs and profit margins are not provided.
- Reasons for product returns are unavailable.
- Some transaction values do not fully match the expected payment calculation; the original recorded values were retained.

## Conclusion

This project demonstrates how Python and Microsoft Excel can be used to transform raw retail transaction data into meaningful business insights.

The analysis highlights the importance of understanding sales concentration, product performance, geographical distribution, and return patterns to support data-driven business decisions.

## Project Files

The following files are included in this repository:

| File | Description |
|---|---|
| [Python Notebook](retail_sales_analysis.ipynb) | Data cleaning, processing, and exploratory data analysis using Python. |
| [Analysis Report](Laporan_Analisis_Penjualan_Ritel_Revisi.pdf) | Business findings, insights, and recommendations. |
| [Excel Workbook](Retail_Sales_Analysis.xlsx) | Cleaned dataset and summarized analysis tables. |
