# University Fee Collection Analysis
### Financial Data Analysis & Reporting

An end-to-end Data Analytics portfolio project covering **Excel**, **SQL (MySQL)**, and **Microsoft Power BI** to reconcile internal transaction records against payment gateway transactions (`PayU`, `CCAvenue`, `Razorpay`) and track settlement variances.

## Dashboard Preview

![Power BI Dashboard Preview](My%20Reco%20Power%20BI%20DB.PNG)

## Key Highlights & Metrics
- **Total Exceptions Identified:** `256` discrepancies across payment gateways and issue categories.
- **Exception Categories Tracked:** `Amount Mismatch`, `Status Mismatch`, `Missing in Gateway`, and `Amount & Status Mismatch`.
- **Variance & Settlement Metrics:** Tracks `Internal_Amount`, `Gateway_Amount`, `Net_Amount_Diff`, and `Total_Abs_Variance` to pinpoint discrepancies quickly.

## Repository Files
- `Internal_Records.csv` & `Gateway_Transactions.csv`: Source internal and payment gateway transaction datasets.
- `Master Excel Data.xlsx`: Excel reconciliation workbook with pivot summary and variance charts.
- `reconciliation_exceptions.csv` & `reconciliation_summary.csv`: SQL reconciliation exception records and aggregated summary outputs.
- Power BI Dashboard (`.pbix`) & Screenshot: Interactive dark-theme executive dashboard with cross-filtering and exception table.

## Tools & Skills Used
- **SQL (MySQL):** Joins, exception classification logic, aggregations, and view creation
- **Microsoft Excel:** Data structuring, pivot tables, variance checks, and charts
- **Microsoft Power BI:** KPI cards, bar/column charts, cross-filtering, visual-level filters, and report formatting
