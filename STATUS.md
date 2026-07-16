# Status

Live checklist of what is left to complete, organized by the data-science
lifecycle. Check a box (`[ ]` -> `[x]`) as you finish. This file is written in
the same checkbox format the portfolio tracking dashboard reads, so a project's
own status rolls up to the portfolio board automatically.

> Project: **<name>** · Stage: **<scoping | data | EDA | modeling | reporting>**

## 1. Scoping
- [ ] Aims written with per-aim cohort/restriction
- [ ] Success criteria / primary outcome defined
- [ ] Data source identified, access secured

## 2. Data collection & processing
- [ ] Raw data landed in `data/raw/` with a metadata card
- [ ] ETL / extraction scripts written and runnable end-to-end
- [ ] Harmonization across cohorts/sources (if any)
- [ ] De-identification (if PHI/sensitive)
- [ ] Analytic frame built in `data/processed/`
- [ ] Missingness audit run; imputation strategy decided

## 3. Exploratory data analysis
- [ ] Table 1 / cohort description
- [ ] Univariate distributions + descriptive plots
- [ ] Correlation / association screening

## 4. Modeling
- [ ] Baseline model + evaluation metric chosen
- [ ] Primary models fit for each aim
- [ ] Validation (CV / holdout / external cohort)
- [ ] Feature importance / interpretability (e.g. SHAP)

## 5. Reporting
- [ ] Publication figures generated (vector PDF + high-DPI PNG)
- [ ] Results tables finalized
- [ ] Manuscript draft
- [ ] README + ARCHITECTURE updated to final state
- [ ] Reproducibility check: fresh clone runs end-to-end
