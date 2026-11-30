# Customer Churn Analytics Portfolio

A four-part, reproducible customer churn analytics portfolio using the 15-row sample supplied with Task 1. All findings are descriptive and educational; the sample is too small to support population-level or causal claims.

## Project tasks

| Task | Deliverables | Status |
|---|---|---|
| 1. Data Quality & Exploratory Analysis | Notebook, cleaned CSV, data-quality summary, README | Complete |
| 2. Business KPI Dashboard | Interactive HTML dashboard, KPI definitions, analysis notebook | Complete — dashboard is a repository-hosted source file, not a published Power BI/Tableau service |
| 3. Segmentation & Recommendation Model | Analysis notebook, customer segment CSV, recommendation memo | Complete — heuristic score, not a trained probability model |
| 4. Executive Analytics Capstone | Executive brief, slide presentation, speaker notes | Complete — recording/PDF export not included; see limitations |

## Start here

- [Task 1](Task-01-Data-Quality-EDA/README.md)
- [Task 2 dashboard](Task-02-Business-KPI-Dashboard/dashboard.html)
- [Task 2 analysis notebook](Task-02-Business-KPI-Dashboard/kpi_dashboard_analysis.ipynb)
- [Task 3 notebook](Task-03-Segmentation-Recommendation-Model/segmentation_model.ipynb)
- [Task 3 segment table](Task-03-Segmentation-Recommendation-Model/customer_segments.csv)
- [Task 3 recommendation memo](Task-03-Segmentation-Recommendation-Model/retention_recommendations.md)
- [Task 4 executive brief](Task-04-Executive-Analytics-Capstone/executive_brief.md)
- [Task 4 slide deck](Task-04-Executive-Analytics-Capstone/presentation.html)
- [Task 4 speaker notes](Task-04-Executive-Analytics-Capstone/speaker_notes.md)

## Reproduce

Use Python 3.10+ with pandas and matplotlib. Run notebooks from their task folders. Relative data paths point to the Task 1 cleaned CSV.

## Important limitations

The current analysis uses 15 sample customers, 7 churned and 8 retained. The dataset does not specify currency, observation date, acquisition cohort or a full time-series history. Revenue-at-risk figures are in unspecified dataset units. The Task 3 risk score is an explainable rule-based prioritization heuristic, not a probability or validated machine-learning model. Scenario impact estimates are illustrative only. No actual customer contact, retention intervention, realized savings, hosted BI publication or presentation recording is claimed.
