# NovaTech Retail Ltd. — Sales Transaction Analysis

## Project Overview

This project analyses retail sales transactions for NovaTech Retail Ltd. using Power BI, Excel and DAX.

The objective is to evaluate sales performance, product profitability, discount patterns, sales-representative contributions and revenue trends.

The analysis is designed to help management understand commercial performance and identify areas that may require further investigation.

## Business Problem

Retail businesses need visibility into revenue, profitability, sales performance and discount activity to make informed commercial decisions.

This project addresses the following questions:

- How much revenue and profit does the business generate?
- Which products contribute most to profitability?
- Which sales representatives generate the most revenue?
- How are discounts distributed across sales activity?
- How does revenue change over time?
- Which locations contribute most to sales?

## Dataset Description

The project documentation describes a retail transaction dataset containing fields including:

- Transaction ID
- Product Name
- Sales Representative
- City / Location
- Units Sold
- Revenue
- Profit
- Discount
- Date of Sale
- Product Category

The underlying transaction dataset is not currently included in the public repository.

## Tools and Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX (Data Analysis Expressions)

## Data Preparation and Analysis

The documented preparation process included:

- Removing incomplete records.
- Standardising product and sales-representative names.
- Formatting date fields for time-based analysis.
- Creating measures for total revenue, total profit, profit margin, net revenue and average discount.
- Examining product, location and sales-representative performance.

## Key Performance Indicators

The existing dashboard documentation reports:

| KPI | Reported value |
|---|---:|
| Total revenue | $953.36K |
| Total profit | $285.57K |
| Units sold | 1,466 |
| Average discount | $5.61 |
| Profit margin | Approximately 30% |

**Metric note:** The monetary figures use the dollar notation in the existing dashboard. The precise calculation basis for the average discount should be confirmed against the original DAX measure.

## Key Findings

### 1. Product Profitability

The Monitor product line was reported to contribute approximately 25% of total profit.

This makes it the leading product line by reported profit contribution in the analysis.

### 2. Sales Representative Performance

Kenny was reported as the highest net-revenue-generating sales representative, contributing approximately 45% of total revenue.

### 3. Discount Patterns

Tunde was reported to have the highest average discount while generating the lowest revenue among the compared sales representatives.

This is an observed relationship in the dataset. It does not independently establish that higher discounts caused lower revenue or profitability.

### 4. Revenue Trends

The dashboard reports fluctuations in revenue throughout the year, including a notable decline in August.

Further investigation would be required to establish the cause of the decline.

### 5. Discount and Profitability Analysis

The existing analysis reports diminishing profit returns at higher discount levels.

This suggests that discount policies may warrant further review, but other factors could also influence profitability.

## Management Recommendations

Based on the reported findings, management could:

- Review product-level profitability.
- Evaluate sales-representative performance using both revenue and profit measures.
- Examine discount policies alongside profit margins.
- Investigate the August revenue decline.
- Compare location-level performance before reallocating sales resources.
- Review the relationship between discount levels, sales volume and profitability.

## Dashboard Preview

![NovaTech Retail Sales Dashboard](Novatechdashboardshort.png)

## Limitations

- The underlying transaction dataset is not currently included in the public repository.
- The Power BI report file is not currently included in the public repository.
- The findings are based on the existing dashboard documentation and have not been independently recalculated from source transactions.
- The exact definition of average discount should be confirmed.
- Observed relationships between discounts and profitability do not establish causation.
- The monetary currency and scale should be confirmed against the source data.
- The recommendations have not been validated through implemented business interventions.

## Project Outcome

This project demonstrates the use of Power BI, Excel and DAX to analyse retail sales performance, product profitability, discount patterns and commercial trends for management reporting.
