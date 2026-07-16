# Architecture

What every directory holds, so anyone (you, a collaborator, or an agent) can
tell at a glance what this repo contains and where new work goes.

## Data flow

```
data/raw ──┐
           ├─► src/data collection and processing ─► data/interim ─► data/processed
data/external ┘                                                          │
                                                                         ▼
                                          src/exploratory data analysis (notebooks/, tables, plots)
                                                                         │
                                                                         ▼
                                          src/modeling ─► reports/figures + reports/
```

## Directories

| Path | Holds | Tracked in git? |
|------|-------|-----------------|
| `data/raw/` | Immutable original drops, exactly as received. Never edited. | No (structure only) |
| `data/external/` | Third-party / reference datasets pulled in for enrichment. | No |
| `data/interim/` | Intermediate transformed data, safe to regenerate. | No |
| `data/processed/` | Final analytic frames the analysis reads from. | No |
| `notebooks/` | Jupyter/Rmd notebooks for EDA and reporting; the dataset-metadata template. | Yes |
| `src/data collection and processing/` | ETL, harmonization, de-identification, metadata/missingness audits. | Yes |
| `src/exploratory data analysis/` | Descriptive stats, correlation, plotting, table generation. | Yes |
| `src/modeling/` | Model fitting, evaluation, survival/regression, feature importance. | Yes |
| `reports/figures/` | Publication-ready figures (vector PDF + high-DPI PNG). | No (structure only) |
| `references/` | Papers, data guides, methods documents. | Yes (small refs) |
| `docs/` | Manuscript drafts and narrative docs. | No (kept local) |

## Conventions

- **Raw is sacred.** Nothing writes back into `data/raw/`. Derivations flow
  raw -> interim -> processed.
- **Every dataset gets a metadata card** from
  `notebooks/dataset-metadata-template.md` (source, license, schema, provenance,
  missingness strategy). Provenance links data to the code commit that made it.
- **Python + R coexist.** Python deps in `requirements.txt`; R deps pinned by
  `renv.lock`. Keep language choice per-step, not per-repo.
- **Secrets** live in `.env` (git-ignored); `env.example` documents the keys.
