# <Project Name>

> One-sentence description of the analytic question and the dataset.

A data-science project scaffold: a reproducible layout for a study that goes
from raw data -> processed analytic frame -> exploratory analysis -> modeling ->
reporting. Python and R coexist here (renv + a Python venv).

**Using this as a template?** See [`ARCHITECTURE.md`](ARCHITECTURE.md) for what
each folder holds and [`STATUS.md`](STATUS.md) for the live checklist of what is
left to build. Replace this README's placeholders as the project takes shape.

---

## 1. Aims

State the analytic aims up front - each with its cohort/restriction so results
are never pooled by accident.

1. **Aim 1 (descriptive).** ...
2. **Aim 2 (association).** ...
3. **Aim 3 (outcome).** ...

## 2. Data source

- Dataset name, version, provider, accession/URL.
- N, units (patients / samples / rows), and any access restrictions.
- **Where it lives:** raw drops in `data/raw/`, the analytic frame in
  `data/processed/`. Real data is git-ignored - see [`data/README.md`](data/README.md).

## 3. Analytic frame

Describe the final analytic table (`data/processed/<name>.csv`), its shape, and
the build pipeline that produces it (which scripts, in what order).

## 4. Reproduce

```bash
# Python
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp env.example .env   # fill in any credentials

# R (if used)
R -e 'renv::restore()'
```

Run order (edit to match your pipeline):

```bash
# 1. collect + harmonize
python "src/data collection and processing/build_frame.py"
# 2. exploratory analysis
jupyter lab notebooks/
# 3. modeling
python "src/modeling/fit_models.py"
```

## 5. Layout

See [`ARCHITECTURE.md`](ARCHITECTURE.md). In short:

```
data/{raw,external,interim,processed}   staged data (git-ignored)
notebooks/                              analysis notebooks + dataset metadata template
src/data collection and processing/     ETL, harmonization, de-identification
src/exploratory data analysis/          descriptive stats, plots, tables
src/modeling/                           models, evaluation, feature importance
reports/figures/                        publication figures
references/                             papers, data guides, methods refs
docs/                                   manuscript drafts (git-ignored)
```

## 6. Data dictionary

Document every dataset with the metadata template in
[`notebooks/dataset-metadata-template.md`](notebooks/dataset-metadata-template.md)
(rich YAML front-matter: source, license, schema, provenance, missingness).

## 7. License / data use

Code license: `<MIT / Apache-2.0 / ...>`. Data is governed separately by its
source agreement and is never committed here.
