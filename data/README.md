# data/

Staged data storage. **Real data is git-ignored** - only this README and the
folder structure (`.gitkeep`) are tracked. Never commit patient/PHI data or data
under a controlled-access agreement.

| Folder | Purpose |
|--------|---------|
| `raw/` | Original, immutable drops exactly as received. Read-only. |
| `external/` | Third-party / reference datasets used for enrichment. |
| `interim/` | Intermediate, regenerable transformations. |
| `processed/` | Final analytic frames the analysis reads from. |

Flow: `raw` (+ `external`) -> `interim` -> `processed`. Nothing writes back into
`raw/`. Document each dataset with the metadata template in
`notebooks/dataset-metadata-template.md`, and record the provenance (which
script/commit produced a processed file).
