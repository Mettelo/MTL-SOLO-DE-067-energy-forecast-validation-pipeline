# Getting started — Electricity Demand Forecast Validation Pipeline

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://duckdb.org/docs/stable/data/csv/overview.html> · <https://www.neso.energy/data-portal/1-day-ahead-demand-forecast>.

## First session (30–90 minutes excluding downloads/install)

1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast) from the resource page https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts ; metadata confirms forecast cardinal points, not full half-hourly forecasts.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Inspect five rows from each source and map one forecast point to its complete window of actual half-hour settlements.

### Direct access and exact file selection

- **[Historic day-ahead forecast resource](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)** — Click Download (CSV); use metadata first to inspect exact fields. Archive updated, freeze actual file.
- **[Forecast first-five API sample](https://api.neso.energy/api/3/action/datastore_search?resource_id=9847e7bb-986e-49be-8138-717b25933fbb&limit=5)** — Publisher API example for inspecting fields without full archive.
- **[2026 actual demand CSV](https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv)** — Download historical actual outturn, record revision.
- **[Actual demand metadata and API](https://www.neso.energy/data-portal/historic-demand-data/historic_demand_data_2026)** — Read definitions of SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND and FORECAST_ACTUAL_INDICATOR.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: September 2026, 30 days × 4 forecasting points = 120 expected date/point combinations; actual half-hour data are aggregated into those point windows.

### First five practical steps
1. Install `pip install pandas duckdb requests`. Download two CSVs, record hashes. Inspect headers with pandas `pd.read_csv(path,nrows=5)` or the API example. Forecast fields from publisher: DAYSAHEAD, TARGETDATE, FORECASTDEMAND, F_Point, FORECAST_TIMESTAMP, CP_ST_TIME/CP_END_TIME; outturn: SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND, FORECAST_ACTUAL_INDICATOR.
2. Filter September, DAYSAHEAD=1, forecasting points OM/DM/Dm/EM (case matters: DM peak vs Dm trough; inspect exact source spellings). Pick latest valid forecast issue timestamp before target local day starts, after confirming timestamps are UTC convert to UK time; if duplicate timestamps disagree, reject group. Archive notes recovered timestamps can be later, so exclude unverifiable or post-target rows and record coverage. Use only actual-indicator A where present; do not mix forecasts into actual.
3. On non-DST date settlement period 1 ends 00:30 and 48 ends 24:00. Derive actual windows using published half-hour end assignments: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48. Before min/max require all expected actual periods for that window, otherwise mark incomplete. No midnight leakage from next date. Validate case/definitions against forecast metadata.
4. Create date × point calendar (30×4 = 120) and left join forecast/outturn aggregates on date and point. Use DuckDB count distinct, row counts, missing and duplicate quality ledger. Compute signed/absolute error only for comparable complete pairs, group by point and day, independently audit five actual extrema by inspecting constituent rows.
5. Run twice from frozen bytes; check unique keys and matching metrics. Export point validation, daily summary, point summary and quality ledger. Explain coverage limitations and no forecast training/no operational grid claims.

**Stop-and-check:** One September target date has a documented forecast point and matching complete actual window; for EM use max ND across SP34–48, not one arbitrary half-hour.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Freeze September 2026 input versions and confirm comparable ND definition and UK clock time. Read official forecast point definitions and actual settlement-period rules.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How many of the 120 expected date/forecast-point combinations have a valid day-ahead forecast and complete matching actual window?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched date/forecast-point combinations without duplicates?

## Days 2–5 — Build

Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND.

Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.

## Days 5–8 — Validate

Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time/definition | Inspect source metadata, five date/point keys and constituent actual windows. | Same ND definition, local clock and matching extrema; unverifiable mapping blocked. |
| T2 — Completeness | Reconcile 120 calendar combinations and all expected actual periods within each window. | All expected points accounted for; incomplete windows unscored; no duplicate facts. |
| T3 — Vintage/fixture | Inject labelled duplicate, invalid period and incomplete-window fixture; audit selected issue timestamp. | Explicit reject/deterministic selection; no hindsight leakage. |
| T4 — Error check | Independently calculate five actual window extrema, errors and MAE/bias. | Agreement at declared precision. |
| T5 — Rerun | Re-run from same raw bytes. | Identical matched keys and metrics; no uncontrolled duplicate. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched point coverage | Valid matched date/point keys / 120 expected keys; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final date/point keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

## Final days — Handover

Document run/recovery and decision; no new forecast model or live grid operation.

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/point_validation.csv, daily_summary.csv, point_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 10–14 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

**Interpretation example (not project results):** Illustrative: evening peak forecast 31,000 MW; actual maximum ND in SP34–48 is 30,500 MW. Error +500 MW; absolute error 500 MW.
