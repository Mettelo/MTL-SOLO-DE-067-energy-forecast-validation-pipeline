# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim.

Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage.

Contract: outputs/interval_validation.csv: settlement_date,settlement_period,forecast_issue,forecast_mw,actual_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv and outputs/quality_ledger.csv.
