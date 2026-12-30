# Getting started — Electricity Demand Forecast Validation Pipeline

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://duckdb.org/docs/stable/data/csv/overview.html> · <https://www.neso.energy/data-portal/1-day-ahead-demand-forecast>.

## First session (30–90 minutes excluding downloads/install)

1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast); use Download or CKAN metadata https://api.neso.energy/api/3/action/datapackage_show?id=1-day-ahead-demand-forecast ; inspect target time, issue date/version, units and demand definition.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Inspect five rows from each CSV and document whether target time and settlement period can be mapped consistently.

## Day 1–2 — Discovery

Freeze input versions and month with complete published horizon. Verify national demand measures are comparable, not total system demand. Inspect local/UTC and settlement-period numbering; avoid DST transition month.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze One fully published 2026 month, suggest September 2026 (no DST clock change); one matching national demand definition (ND, not TSD); select a single day-ahead forecast vintage per target settlement period, document published issue semantics. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How many target half-hours have both comparable forecast and outturn?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched intervals without duplicates?

## Days 2–5 — Build

Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim.

Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/interval_validation.csv: settlement_date,settlement_period,forecast_issue,forecast_mw,actual_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv and outputs/quality_ledger.csv.

## Days 5–8 — Validate

Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time/definition | Inspect metadata and five interval keys against source. | Same ND definition, time basis and horizon; unverifiable mapping blocked. |
| T2 — Completeness | Reconcile expected calendar to both files, matched/unmatched. | Every expected interval accounted for; no duplicate facts. |
| T3 — Vintage/fixture | Inject labelled duplicate and invalid period fixture; audit chosen vintage. | Explicit reject/deterministic selection; no hindsight leakage. |
| T4 — Error check | Calculate five errors and MAE/bias independently. | Agreement at declared precision. |
| T5 — Rerun | Re-run from same raw bytes. | Identical matched keys and metrics; no uncontrolled duplicate. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched interval coverage | Valid matched unique intervals / expected calendar intervals; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final interval keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

## Final days — Handover

Document run/recovery and decision; no new forecast model or live grid operation.

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/interval_validation.csv, daily_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 10–14 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

**Interpretation example (not project results):** Illustrative: forecast 31,000 MW, actual 30,500 MW; error +500 MW and absolute error 500 MW.
