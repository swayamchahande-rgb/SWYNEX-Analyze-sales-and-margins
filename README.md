# SWYNEX Data Analyst Internship — Task 02: Analyze Sales and Margins

## Project Overview
This repository contains the sales, gross profit, margin, and return rate analysis for the **Retail Profitability (Simulated)** project. Using the cleaned dataset produced in Task 01 (`retail-sales-clean.csv`), this analysis computes KPI metrics across months, regions, and product categories while reconciling excluded records and validating business rules.

## Original-to-Output Workflow
1. **Input Ingestion:** Loaded `retail-sales-clean.csv` (500 deduplicated valid orders from Task 01) and cross-referenced schema rules from `data-dictionary.csv` and `kpi-definitions.pdf`.
2. **Date Filtering & Reconciliation:** Separated 490 valid-date records (`2026-01` to `2026-05`) for time-series analysis and isolated 10 `INVALID_DATE_NULLIFIED` records (`$17,860.00` net sales, `$7,074.55` gross profit) so total revenue reconciles 100% (`$726,040.00` across all 500 records).
3. **KPI Computation:** Calculated `net_sales`, `gross_profit`, `margin_pct`, and `return_rate` strictly on valid non-returned orders (`returned == 0`) for revenue/profit and all valid orders for return rates.
4. **Template Population & Summarization:** Populated `analysis-template-completed.xlsx` across `Template` (Month × Region × Category), `Month_Category_Summary`, and `Reconciliation` sheets.
5. **Validation Testing:** Executed 3 validation test cases (`T01`–`T03`) in `validation-results.csv` confirming accuracy, edge-case handling (`N/A` margin when net sales = 0), and constraint adherence.

## Key Findings (490 Valid-Date Orders)
- **Overall Performance:** Net Sales = **$708,180.00** | Gross Profit = **$250,148.50** | Gross Margin = **35.32%** | Return Rate = **7.96%**.
- **Top Category by Revenue & Profit:** **Home** led with **$194,450.00** in net sales and **$70,609.91** in gross profit (**36.31%** margin).
- **Peak Month:** **May 2026 (`2026-05`)** achieved the highest monthly net sales (**$151,170.00**) and lowest return rate (**3.85%**).
- **Edge Case Observation:** In `2026-02 | East | Accessories`, 100% of orders were returned (`net_sales = $0.00`), so `margin_pct` was safely reported as `N/A` per KPI rules.

## Assumptions, Decisions & Limitations
- **Null-Date Exclusion Decision:** 10 records with null dates cannot be assigned to a calendar month without fabricating timestamps; therefore, they are excluded from monthly tables and reported in the `Reconciliation` tab.
- **Imputed Price Assumption:** 8 records with category-median imputed `unit_price` from Task 01 are retained as valid transactions.
- **Limitation:** Analysis covers 5 months (`Jan–May 2026`) of simulated data; seasonal annual trends and return restocking costs are not modeled.

## How to Reproduce
1. Open `task2_sales_margins.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells to generate `analysis-template-completed.xlsx` and `validation-results.csv`.
