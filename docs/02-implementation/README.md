# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND.

Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible.

Contract: outputs/point_validation.csv: target_date,forecast_point,window_start_period,window_end_period,expected_actual_periods,observed_actual_periods,forecast_issue,forecast_mw,actual_extremum_mw,match_status,error_mw,abs_error_mw; outputs/daily_summary.csv, outputs/point_summary.csv and outputs/quality_ledger.csv.
