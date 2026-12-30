# Delivery repository structure

```
README.md
CONTRIBUTIONS.md
project/                 # specification and rubric
config/                  # scope and settings/splits
analysis/                # notebooks, QGIS/BI projects, SQL or scripts
src/                     # reusable code if applicable
data/raw/                # original data kept locally (ignored)
data/processed/          # generated data kept locally (ignored)
data/metadata/            # source manifest and dictionaries
docs/01-discovery/       # requirements, profile, scope
docs/02-implementation/  # methods and decisions
docs/03-validation/      # tests and evidence
docs/04-handover/        # recommendation and runbook
outputs/                 # required shareable outputs
evaluation/              # model evidence where applicable
tests/                   # executable or manual checks
submission/              # completed evidence index
```

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/point_validation.csv, daily_summary.csv, point_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.

Use clear relative paths and preserve data licensing. Add files as you implement; placeholders are not completed work.


The master also contains `project/PRACTICAL_WALKTHROUGH.md`, the recommended implementation pathway.
