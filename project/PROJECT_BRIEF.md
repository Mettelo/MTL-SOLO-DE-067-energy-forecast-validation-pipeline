# Project brief — MTL-SOLO-DE-067

**Electricity Demand Forecast Validation Pipeline** | Data Engineering | 10–14 days | Intermediate | Solo

## Commission
Historic forecast and outturn files are separate, so analysts cannot reliably see day-ahead forecast errors without consistent time alignment and data quality checks.

Stakeholder: Energy data operations analyst. Decision: Can an auditable local pipeline supply reconciled half-hour forecasts/outturns with transparent exceptions?

## Scope
One fully published 2026 month, suggest September 2026 (no DST clock change); one matching national demand definition (ND, not TSD); select a single day-ahead forecast vintage per target settlement period, document published issue semantics.

## Required questions
1. How many target half-hours have both comparable forecast and outturn?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched intervals without duplicates?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Freeze input versions and month with complete published horizon. Verify national demand measures are comparable, not total system demand. Inspect local/UTC and settlement-period numbering; avoid DST transition month.
- R2: Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim.
- R3: Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage.
- R4: Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture.
- R5: Document run/recovery and decision; no new forecast model or live grid operation.

## Data
1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast); use Download or CKAN metadata https://api.neso.energy/api/3/action/datapackage_show?id=1-day-ahead-demand-forecast ; inspect target time, issue date/version, units and demand definition.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

## Output contract
outputs/interval_validation.csv: settlement_date,settlement_period,forecast_issue,forecast_mw,actual_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv and outputs/quality_ledger.csv.

## Acceptance and handover
- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/interval_validation.csv, daily_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched interval coverage | Valid matched unique intervals / expected calendar intervals; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final interval keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
