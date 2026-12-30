# Local build and reproducibility

Python, DuckDB/SQL, pandas; use local files and optional CKAN API; no paid cloud or scheduler.

1. **Explore and scope:** Freeze September 2026 input versions and confirm comparable ND definition and UK clock time. Read official forecast point definitions and actual settlement-period rules.
2. **Prepare data:** Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND.
3. **Build and analyse:** Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible.
4. **Evaluate and validate:** Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay.
5. **Recommend and hand over:** Document run/recovery and decision; no new forecast model or live grid operation.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
