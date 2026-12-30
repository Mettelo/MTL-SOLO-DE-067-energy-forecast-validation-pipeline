# Local build and reproducibility

Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler.

1. **Explore and scope:** Freeze input versions and month with complete published horizon. Verify national demand measures are comparable, not total system demand. Inspect local/UTC and settlement-period numbering; avoid DST transition month.
2. **Prepare data:** Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim.
3. **Build and analyse:** Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage.
4. **Evaluate and validate:** Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture.
5. **Recommend and hand over:** Document run/recovery and decision; no new forecast model or live grid operation.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/interval_validation.csv: settlement_date,settlement_period,forecast_issue,forecast_mw,actual_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv and outputs/quality_ledger.csv.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.
