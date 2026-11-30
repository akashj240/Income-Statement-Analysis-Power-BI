# Income Statement Analysis | Power BI

## Project Overview

This project presents an interactive Income Statement Analysis dashboard built using Microsoft Power BI.

The dashboard analyzes financial performance across the 2019–2020 period, providing a view of revenue, expenses, profitability, and net income. It allows users to compare financial performance across years and explore revenue trends over time.

## Objectives

- Analyze revenue and cost of goods sold (COGS).
- Evaluate gross profit and operating performance.
- Review finance costs and income before tax.
- Analyze tax and net income.
- Compare current-period performance with the previous year.
- Explore monthly revenue trends and account-level financial results.

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel

## Dataset

The project uses an Excel workbook containing journal transaction data and a Chart of Accounts (COA).

The dataset includes information such as:

- Date
- Division
- Transaction type
- Account
- Trial balance amount
- Account classification

The data covers the 2019–2020 period.

## Dashboard Features

### Income Statement

The report presents key financial categories:

- Revenue
- Cost of Goods Sold
- Gross Profit
- Earnings Before Interest and Tax
- Finance Cost
- Net Income Before Tax
- Tax
- Net Income

### Financial Performance Comparison

The dashboard compares current-period values with previous-year values and displays percentage change.

### KPI Cards

Key financial indicators are displayed through KPI cards to support quick performance review.

### Revenue Trend Analysis

A monthly revenue trend chart helps visualize changes in revenue over time.

### Account-Level Analysis

The report includes an account-level view of net income and financial performance.

### Interactive Filters

Year and month slicers allow users to filter the report and explore financial results for selected periods.

## Data Preparation

The data was prepared using Power Query.

The preparation process included:

- Transforming journal data into a reporting-friendly structure
- Unpivoting and renaming columns
- Applying data types
- Creating reporting fields
- Preparing financial data for analysis

## Key Insights

The dashboard can be used to investigate:

- Changes in revenue between reporting periods
- Cost of goods sold and its impact on gross profit
- Changes in finance costs
- Profitability before and after tax
- Net income performance
- Monthly revenue patterns

Specific business conclusions should be drawn by reviewing the figures and filters selected in the report.

## How to Use

1. Download or clone this repository.
2. Open `Income Statement Analysis.pbix` using Microsoft Power BI Desktop.
3. If Power BI requests the source data, update the file path to the Excel dataset.
4. Refresh the data.
5. Use the year and month slicers to explore the report.
6. Review the income statement, KPI cards, revenue trend, and account-level analysis.

## Project Files

| File | Description |
|---|---|
| `Income Statement Analysis.pbix` | Power BI report |
| `data/Income_statement_dataset.xlsx` | Source Excel dataset |
| `screenshots/dashboard.png` | Dashboard preview |
| `README.md` | Project documentation |

## Author

Akash Jain

## Disclaimer

This project is intended for educational and portfolio purposes. Financial figures and conclusions are based on the provided dataset and should not be treated as audited financial statements or investment advice.
