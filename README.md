# Fitness Subscription Analytics — Tableau

## Project Overview

This project was completed as part of TripleTen's Sprint 7: Advanced Business Analytics. The objective is to analyze customer retention, forecast subscription revenue, and evaluate customer acquisition cost (CAC) against customer lifetime value (LTV) using Tableau.

## Tools and Skills

- Tableau Public and Microsoft Excel
- Data modeling and calculated fields
- Customer cohort analysis and retention visualization
- Time-series forecasting
- CAC and LTV analysis

## Data Model

The dataset contains two tables:

- **Customers:** Customer ID, subscription plan, country, acquisition channel, and CAC.
- **Transactions:** Customer ID, transaction date, transaction ID, transaction type, product, and revenue.

The tables are related using Customer ID.

![Data Model](screenshots/data_model.png)

## 1. Customer Cohort Analysis

Customers are grouped by their subscription start month. Retention is calculated as the number of active customers divided by the original cohort size.

| Months since start | Approximate retention |
|---:|---:|
| 0 | 100% |
| 1 | 85% |
| 2 | 78% |
| 3 | 50% |
| 6 | 44% |
| 12 | 36% |
| 24 | 29% |

The largest decline occurs between months 2 and 3, when retention falls by approximately 28 percentage points. By month 3, approximately half of customers are no longer observed as active. This suggests that the first three months are critical for customer retention.

Transaction activity is a proxy for retention; it does not establish actual cancellation dates or annual subscription coverage. Longer follow-up periods are available for earlier cohorts only.

![Customer Cohort Analysis](screenshots/cohort_analysis.png)

## 2. Revenue Forecast

A 12-month subscription revenue forecast was developed using Tableau's exponential smoothing model with additive level and trend. The forecast includes transactions categorized as Subscription.

| Forecast parameter | Value |
|---|---|
| Historical period | January 2024 – January 2026 |
| Forecast period | February 2026 – January 2027 |
| Forecast length | 12 months |
| Seasonal cycle evaluated | 12 months |
| Seasonal pattern | None detected |
| Prediction interval | 95% |
| Periods ignored | 0 |

### Key Findings

- Initial monthly forecast: $186,694
- Final monthly forecast: $267,483
- Projected monthly revenue increase: $80,789 (43.27%)
- Estimated total forecast revenue: approximately $2.73 million

The forecast indicates continued revenue growth without a detected recurring seasonal pattern. The total is estimated from the linear forecast endpoints, rather than an export of individual monthly forecasts.

### Model Performance

| Metric | Value |
|---|---:|
| RMSE | 6,831 |
| MAE | 3,988 |
| MASE | 0.49 |
| MAPE | 15.2% |
| AIC | 451 |

![Revenue Forecast](screenshots/revenue_forecast.png)

## 3. CAC vs. LTV Analysis

Cumulative transaction revenue was compared against total customer acquisition costs to identify the revenue-based break-even point for the 2024 and 2025 customer cohorts.

| Metric | 2024 cohort | 2025 cohort |
|---|---:|---:|
| Total CAC | $501,537 | $1,162,459 |
| Cumulative LTV at break-even | $505,199 | $1,208,333 |
| Break-even month (months since start) | 4 | 6 |
| Revenue above CAC at break-even | $3,662 | $45,874 |

The 2024 cohort recovered its acquisition costs at month 4, while the 2025 cohort reached break-even at month 6. The 2025 cohort required two additional months. Total CAC was independently validated against the original CAC field in the customers table.

LTV is represented by cumulative revenue across all transaction categories, not profit-based lifetime value. Consequently, this is a revenue-based acquisition cost recovery measure, not a profitability measure.

![CAC vs. LTV](screenshots/cac_vs_ltv.png)

## Business Recommendations

- Prioritize customer engagement during the first three months.
- Investigate the significant retention decline at month 3.
- Develop targeted subscription renewal and retention campaigns.
- Evaluate acquisition channel efficiency to reduce CAC payback periods.
- Monitor actual revenue against forecasted revenue regularly.

## Repository Structure

```text
fitness-subscription-analytics-tableau/
├── README.md
├── report.twbx
├── data/
│   └── Fitness_Subscriptions_Dataset.xlsx
└── screenshots/
    ├── cohort_analysis.png
    ├── revenue_forecast.png
    ├── cac_vs_ltv.png
    └── data_model.png
```

## Conclusion

This project demonstrates how business intelligence and advanced analytics can support subscription-based businesses in improving customer retention, forecasting revenue, and evaluating acquisition efficiency.
