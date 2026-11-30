# KPI Definitions & Validation

| KPI | Formula | Scope / interpretation |
|---|---|---|
| Churn rate | Churned customers ÷ customers in filtered scope × 100 | Snapshot share; no time period is supplied. |
| Retention rate | Non-churned customers ÷ customers in filtered scope × 100 | Complement of churn rate for this binary sample. |
| Monthly revenue at risk | Sum of MonthlyCharges where Churn = Yes | Exposure among churned records, not expected loss or recoverable revenue. |
| Annualized revenue at risk | Monthly revenue at risk × 12 | Simple run-rate illustration; assumes monthly charges persist unchanged. |
| Average tenure | Mean TenureMonths | Arithmetic mean among filtered customers. |

## Manual baseline check

- Customers = 15.
- Churned = 7; retained = 8.
- Churn rate = 7 / 15 × 100 = 46.67%.
- Retention rate = 8 / 15 × 100 = 53.33%.
- Sum of churned MonthlyCharges = 409.93.
- Annualized exposure = 409.93 × 12 = 4,919.16.
- Average tenure = 282 / 15 = 18.8 months.

Filters are applied to the rows first, then every KPI is recalculated using the filtered denominator. Empty selections display a dash rather than divide by zero. Charges have no currency field; therefore no currency symbol is used.
