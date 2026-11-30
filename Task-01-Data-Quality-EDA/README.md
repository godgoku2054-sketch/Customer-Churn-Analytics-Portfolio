# Task 1 — Data Quality & Exploratory Analysis

This folder contains the reproducible notebook and findings for the customer churn sample.

## Files
- `cleaned_customer_churn.csv` — analysis input already present in the repository.
- `customer_churn_eda.ipynb` — data profile, validation, outlier review and EDA.
- `data_quality_summary.md` — audit results, findings, assumptions and limitations.

## Run locally
```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook customer_churn_eda.ipynb
```
Run all cells. The notebook writes tables and charts to an `outputs/` folder.

**Data provenance note:** the source CSV available here is already labelled as cleaned. The original raw file was not present, so this submission accurately reports validation of the cleaned input rather than inventing a raw cleaning history.