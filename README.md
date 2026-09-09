# 2026 Financial Performance & Forecast

## Overview

This project is an end-to-end financial analytics case study using synthetic law-firm data. The objective was to evaluate firm performance, identify key financial trends and risks, forecast year-end collections, and communicate the results through executive-level reporting.

The project demonstrates the full analytical lifecycle from data quality and financial analysis through forecasting, visualization, and AI-assisted financial commentary.

> **Note:** All financial data used in this project is synthetic and was created solely for portfolio and demonstration purposes.

## Business Questions

The analysis was designed to answer:

- How is the firm performing overall in 2026?
- How does performance compare with 2025?
- Which practice groups are driving performance?
- Where are the largest financial risks or opportunities?
- What are expected full-year 2026 collections?

## Analytical Process

### 1. Data Profiling & Quality

The raw dataset was profiled for completeness, validity, and consistency before financial analysis.

Business-rule checks were created to identify issues such as duplicate records, missing values, invalid headcount, and invalid billable-hour values. Flagged records were investigated and corrected before the dataset was re-profiled and validated.

### 2. Financial Analysis

Key financial and operational KPIs included:

- Collections
- Budget Variance
- Profit & Profit Margin
- Utilization
- Realization
- Collection Rate
- Revenue per Attorney

2026 YTD collections reached **$482.84M**, with a **34.54% modeled profit margin**, while collections remained **2.52% below budget**.

### 3. Practice Group Analysis

Seven of eight practice groups experienced positive year-over-year collections growth.

**Litigation was the only declining practice group, falling 8.06% year over year.**

Further analysis showed deterioration across multiple stages of the revenue cycle:

- Utilization: 65% → 61%
- Realization: 91% → 88%
- Collection Rate: 92% → 89%

The analysis identifies where performance deteriorated but does not assume causation. Client-, matter-, and attorney-level data would be required for further root-cause analysis.

### 4. Forecasting

A **Holt-Winters time-series model** was developed in Python to account for historical trend and seasonality in monthly collections.

The model was back-tested before producing the year-end forecast:

- MAPE: **4.07%**
- MAE: **$2.39M/month**
- Sep–Dec Forecast: **$257.95M**
- FY2026 Forecast: **$740.79M**

### 5. Power BI Dashboard

An executive Power BI dashboard was developed to communicate:

- Firm-level KPIs
- Budget performance
- Monthly collections trends
- Practice-group performance
- Year-over-year growth
- Full-year forecast

### 6. AI Executive Financial Commentary

The OpenAI API was incorporated as a communication layer on top of validated financial analytics.

Structured, validated KPIs are provided to the model with prompt guardrails that prohibit unsupported causal conclusions. The model generates concise executive commentary highlighting key findings, risks, and areas for further investigation, with human analyst review remaining the final control.

## Tools & Technologies

- Excel
- SQL concepts
- Python
- Pandas
- Statsmodels
- Holt-Winters Exponential Smoothing
- Power BI
- DAX
- Jupyter Notebook
- OpenAI API
- Git / GitHub

## Key Takeaway

This project demonstrates an end-to-end approach to financial analytics: **data validation → financial analysis → drill-down analysis → forecasting → visualization → AI-assisted executive communication.**

Rather than simply reporting financial results, the analysis focuses on translating data into actionable insights while distinguishing observed performance from conclusions requiring further investigation.

## Author

**Ximena Bustamante**

MBA | Data & Financial Analytics