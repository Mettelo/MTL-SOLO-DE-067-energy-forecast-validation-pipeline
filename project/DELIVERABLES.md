# Deliverables — MTL-SOLO-DE-067

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/point_validation.csv, daily_summary.csv, point_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Minimum evidence |
|---|---|
| D1 | Actual source links/version/date/hash/licence; scope, stakeholder, grain, field mapping, actual input counts and assumptions; predeclared sample/splits/thresholds where relevant. |
| D2 | Runnable implementation or editable project; reproducible configuration, input/output paths, transformation decisions and clear failure messages. Implement the specific contract below. |
| D3 | Actual measured K1–K4, numerator/denominator/units and quality exceptions; editable table and labelled visual(s), no invented values. |
| D4 | Executed T1–T5, expected vs observed evidence, independently recomputed checks, defects and retest. |
| D5 | One-page sponsor decision, 3 measured findings, 2 next actions, one uncertainty, scope boundary, runbook with instructions for source acquisition, setup, run/refresh and checks. |
| D6 | Evidence index D1–D6, AC1–AC6, T1–T5, K1–K4; review access, exact commit/tag, assistance attribution. |

## Contract
outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.

Equivalent paths/tools allowed only if evidence map and contract are preserved. Use labelled fixtures only for testing. Output should not contain unrestricted redistribution of data contrary to licence.
