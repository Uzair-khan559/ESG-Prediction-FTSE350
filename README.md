# Predicting Corporate ESG Performance Using Financial and Firm-Level Characteristics

**A machine learning analysis of UK listed companies (FTSE 350, 2019–2025)**

MSc Business Analytics, BUSI1783 Business Analytics Project, University of Greenwich
Author: Ahmad Uzair Khan | Supervisor: Dr Haining Wang

## What this repository contains

| Path | Content |
|---|---|
| `ESG_Analysis.ipynb` | Complete, executed analysis notebook (data loading, matching, cleaning, descriptive statistics, regression, machine learning, figures) |
| `ESG_Analysis.pdf` | PDF export of the executed notebook |
| `outputs/analysis_dataset_anonymised.csv` | Final analysis dataset used for all models (firm identifiers anonymised) |
| `outputs/table_*.csv` | Every results table reported in the project |
| `figures/` | All figures as 300 dpi PNG files |
| `requirements.txt` | Python packages needed to run the notebook |

## Data sources

* **LSEG Workspace** (formerly Refinitiv Eikon): ESG Score, Environmental, Social and Governance pillar scores and ESG Controversies score for FTSE 350 constituents, rolling nine fiscal years, plus TRBC industry classification.
* **ORBIS** (Bureau van Dijk, Moody's): financial statements of FTSE 350 companies, 2018–2025 (total assets, revenue, net income, debt, current ratio, date of incorporation).

Both databases were accessed through the University of Greenwich library. No Kaggle data is used.

**Licensing.** The raw LSEG and ORBIS exports are licensed to the University and cannot be redistributed, so they are not included in this repository. `outputs/analysis_dataset_anonymised.csv` contains the final model variables with company names and ISINs replaced by a numeric `FIRM_ID`, which allows every model result to be checked.

## Method in brief

1. LSEG ESG scores are matched to ORBIS accounts by ISIN and period end date (closing dates within 45 days).
2. Financial and real estate firms are excluded; continuous predictors are winsorised at the 1st/99th percentiles; rows with missing model variables are removed (listwise deletion).
3. Explanatory model: multiple linear regression with sector and year effects and company-clustered standard errors (hypotheses H1–H6).
4. Predictive models: Multiple Linear Regression, Decision Tree, Random Forest and Gradient Boosting, compared with a mean baseline. The train/test split (80:20) is made **by company** so that no company appears in both sets; hyperparameters are tuned with 5-fold GroupKFold cross-validation on the training set only.
5. Evaluation on the test set with R², RMSE and MAE; permutation feature importance.

## How to reproduce

```bash
pip install -r requirements.txt
```

Place the original LSEG and ORBIS Excel exports in a `data/` folder next to the notebook, open `ESG_Analysis.ipynb` in Jupyter and choose **Kernel → Restart & Run All**. A fixed random seed (42) makes all results repeat exactly.
