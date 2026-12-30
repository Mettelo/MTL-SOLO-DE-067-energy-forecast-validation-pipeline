# Electricity Demand Forecast Validation Pipeline

**MTL-SOLO-DE-067 · Mettelo Solo Project · Data Engineering · Intermediate · 10–14 days · One participant**

## 1. What you are building

Historic forecast and outturn files are separate, so analysts cannot reliably see day-ahead forecast errors without consistent time alignment and data quality checks.

**Stakeholder:** Energy data operations analyst (simulated professional assignment).

**Business decision:** Can an auditable local pipeline supply reconciled half-hour forecasts/outturns with transparent exceptions?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast); use Download or CKAN metadata https://api.neso.energy/api/3/action/datapackage_show?id=1-day-ahead-demand-forecast ; inspect target time, issue date/version, units and demand definition.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

**What to look for:** Forecast issue date/time (if published), target date/period or datetime, forecast national demand MW, actual settlement date/period and National Demand MW; source timestamps and version. Verify meaning and time zone from metadata.

**Scope:** One fully published 2026 month, suggest September 2026 (no DST clock change); one matching national demand definition (ND, not TSD); select a single day-ahead forecast vintage per target settlement period, document published issue semantics.

**First checkpoint:** Inspect five rows from each CSV and document whether target time and settlement period can be mapped consistently.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How many target half-hours have both comparable forecast and outturn?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched intervals without duplicates?

## 4. How to complete the project

1. **Explore and scope:** Freeze input versions and month with complete published horizon. Verify national demand measures are comparable, not total system demand. Inspect local/UTC and settlement-period numbering; avoid DST transition month.
2. **Prepare data:** Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim.
3. **Build and analyse:** Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage.
4. **Evaluate and validate:** Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture.
5. **Recommend and hand over:** Document run/recovery and decision; no new forecast model or live grid operation.

**Tools:** Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler.

**Learning resources:** <https://duckdb.org/docs/stable/data/csv/overview.html> · <https://www.neso.energy/data-portal/1-day-ahead-demand-forecast>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** config/source_scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** src/build.py and sql/ (or equivalent) with stage/join/validation
- **D3 — Measured results:** outputs/interval_validation.csv, daily_summary.csv, quality_ledger.csv
- **D4 — Validation:** test results, reconciliation SQL or workbook
- **D5 — Handover:** runbook.md + recommendation.md
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched interval coverage | Valid matched unique intervals / expected calendar intervals; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final interval keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: forecast 31,000 MW, actual 30,500 MW; error +500 MW and absolute error 500 MW.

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
