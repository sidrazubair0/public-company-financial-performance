[README.md](https://github.com/user-attachments/files/36327337/README.md)
# Public Company Financial Performance Analysis

## Project Overview

This project analyzes the financial performance of Microsoft, Alphabet, and Amazon using financial data retrieved from the SEC Company Facts API.

The goal is to compare revenue growth, operating profitability, net profitability, operating cash flow, capital expenditure, and free cash flow.

## Business Problem

Investment research and corporate finance teams need consistent financial information to evaluate business growth, profitability, financial health, and cash generation.

This project builds a reproducible data pipeline and comparative analysis to support those decisions.

## Companies Covered

- Microsoft
- Alphabet
- Amazon

## Data Source

U.S. Securities and Exchange Commission (SEC), Company Facts API:
https://www.sec.gov/edgar/sec-api-documentation

The dataset contains reported annual financial information. Original SEC tags and filing metadata are retained in the audit dataset where available.

## Key Metrics

- Revenue
- Revenue growth
- Operating income
- Operating margin
- Net income
- Net profit margin
- Operating cash flow
- Capital expenditure
- Free cash flow
- Free cash flow margin
- Total assets

## Repository Structure

- `data/processed/`: cleaned and audit datasets
- `notebooks/`: data extraction and analysis notebook
- `outputs/figures/`: generated financial charts

## Methodology and Limitations

- Financial facts are retrieved from the SEC Company Facts API.
- Monetary values are standardized to USD millions.
- Free cash flow is calculated as operating cash flow minus capital expenditure.
- Original SEC tags and filing metadata are retained for traceability.
- SEC tag definitions and presentation can change over time; tag transitions require review.
- Microsoft has a June fiscal year-end, while Alphabet and Amazon have December fiscal year-ends. Fiscal-year comparisons therefore do not represent identical calendar periods.
- Missing values are not automatically replaced with zero or estimates.

## Current Deliverables

- Analysis-ready financial dataset
- Financial audit dataset
- Revenue trend visualization
- Operating margin visualization
- Free cash flow visualization

## Tools

Python, pandas, NumPy, Matplotlib, requests, SEC Company Facts API, Google Colab.

## Project Status

Phase 1: SEC data extraction, standardization, and initial visualization.

Further work will include SQL analysis, an interactive Power BI dashboard, and a decision-oriented executive report.
