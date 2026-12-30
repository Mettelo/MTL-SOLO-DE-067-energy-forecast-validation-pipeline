# Project brief — MTL-SOLO-DE-067

**Electricity Demand Forecast Validation Pipeline** | Data Engineering | 10–14 days | Intermediate | Solo

## Commission
Historic forecast and outturn files are separate, so analysts cannot reliably see day-ahead forecast errors without consistent time alignment and data quality checks.

Stakeholder: Energy data operations analyst. Decision: Can an auditable local pipeline reconcile four daily day-ahead demand-forecast points with their corresponding actual demand extrema, with transparent exceptions?

## Scope
September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point.

## Required questions
1. How many of the 120 expected date/forecast-point combinations have a valid day-ahead forecast and complete matching actual window?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched date/forecast-point combinations without duplicates?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Freeze September 2026 input versions and confirm comparable ND definition and UK clock time. Read official forecast point definitions and actual settlement-period rules.
- R2: Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND.
- R3: Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible.
- R4: Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay.
- R5: Document run/recovery and decision; no new forecast model or live grid operation.

## Data
1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast) from the resource page https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts ; metadata confirms forecast cardinal points, not full half-hourly forecasts.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

## Output contract
outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.

## Acceptance and handover
- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/point_validation.csv, daily_summary.csv, point_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched point coverage | Valid matched date/point keys / 120 expected keys; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final date/point keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
