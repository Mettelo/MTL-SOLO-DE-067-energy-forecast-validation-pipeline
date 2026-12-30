# Electricity Demand Forecast Validation Pipeline

**MTL-SOLO-DE-067 · Mettelo Solo Project · Data Engineering · Intermediate · 10–14 days · One participant**

## 1. What you are building

Historic forecast and outturn files are separate, so analysts cannot reliably see day-ahead forecast errors without consistent time alignment and data quality checks.

**Stakeholder:** Energy data operations analyst (simulated professional assignment).

**Business decision:** Can an auditable local pipeline reconcile four daily day-ahead demand-forecast points with their corresponding actual demand extrema, with transparent exceptions?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Historic forecast CSV (29 Dec 2026 snapshot)](https://api.neso.energy/dataset/8fbc8a09-06af-4c90-886f-d3025d38a349/resource/9847e7bb-986e-49be-8138-717b25933fbb/download/202612291205_archive_1dayahead.csv)
- [Live historic forecast resource (if dated URL changes)](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)



1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast) from the resource page https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts ; metadata confirms forecast cardinal points, not full half-hourly forecasts.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

### Direct access and exact file selection

- **[Historic day-ahead forecast resource](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)** — Click Download (CSV); use metadata first to inspect exact fields. Archive updated, freeze actual file.
- **[Forecast first-five API sample](https://api.neso.energy/api/3/action/datastore_search?resource_id=9847e7bb-986e-49be-8138-717b25933fbb&limit=5)** — Publisher API example for inspecting fields without full archive.
- **[2026 actual demand CSV](https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv)** — Download historical actual outturn, record revision.
- **[Actual demand metadata and API](https://www.neso.energy/data-portal/historic-demand-data/historic_demand_data_2026)** — Read definitions of SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND and FORECAST_ACTUAL_INDICATOR.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** Forecast DAYSAHEAD, TARGETDATE, FORECASTDEMAND (MW), F_Point, FORECAST_TIMESTAMP, CP_ST_TIME/CP_END_TIME; outturn SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND (MW), FORECAST_ACTUAL_INDICATOR. Verify actual labels, issue timezone and exact case from source metadata.

**Scope:** September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point.

**First checkpoint:** Inspect five rows from each source and map one forecast point to its complete window of actual half-hour settlements.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How many of the 120 expected date/forecast-point combinations have a valid day-ahead forecast and complete matching actual window?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched date/forecast-point combinations without duplicates?

## 4. How to complete the project

1. **Explore and scope:** Freeze September 2026 input versions and confirm comparable ND definition and UK clock time. Read official forecast point definitions and actual settlement-period rules.
2. **Prepare data:** Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND.
3. **Build and analyse:** Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible.
4. **Evaluate and validate:** Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay.
5. **Recommend and hand over:** Document run/recovery and decision; no new forecast model or live grid operation.

**Recommended path:** Default: September 2026, 30 days × 4 forecasting points = 120 expected date/point combinations; actual half-hour data are aggregated into those point windows.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One September target date has a documented forecast point and matching complete actual window; for EM use max ND across SP34–48, not one arbitrary half-hour.

**Tools:** Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler.

**Learning resources:** <https://duckdb.org/docs/stable/data/csv/overview.html> · <https://www.neso.energy/data-portal/1-day-ahead-demand-forecast>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/point_validation.csv, daily_summary.csv, point_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched point coverage | Valid matched date/point keys / 120 expected keys; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final date/point keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: evening peak forecast 31,000 MW; actual maximum ND in SP34–48 is 30,500 MW. Error +500 MW; absolute error 500 MW.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-DE-067-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

---
**Mettelo — Built for What’s Next**
