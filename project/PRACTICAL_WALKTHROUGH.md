# Practical implementation walkthrough — Electricity Demand Forecast Validation Pipeline

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: September 2026, 30 days × 4 forecasting points = 120 expected date/point combinations; actual half-hour data are aggregated into those point windows.

## 2. Acquire actual data
- **[Historic day-ahead forecast resource](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)** — Click Download (CSV); use metadata first to inspect exact fields. Archive updated, freeze actual file.
- **[Forecast first-five API sample](https://api.neso.energy/api/3/action/datastore_search?resource_id=9847e7bb-986e-49be-8138-717b25933fbb&limit=5)** — Publisher API example for inspecting fields without full archive.
- **[2026 actual demand CSV](https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv)** — Download historical actual outturn, record revision.
- **[Actual demand metadata and API](https://www.neso.energy/data-portal/historic-demand-data/historic_demand_data_2026)** — Read definitions of SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND and FORECAST_ACTUAL_INDICATOR.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Install `pip install pandas duckdb requests`. Download two CSVs, record hashes. Inspect headers with pandas `pd.read_csv(path,nrows=5)` or the API example. Forecast fields from publisher: DAYSAHEAD, TARGETDATE, FORECASTDEMAND, F_Point, FORECAST_TIMESTAMP, CP_ST_TIME/CP_END_TIME; outturn: SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND, FORECAST_ACTUAL_INDICATOR.

### Step 2
Filter September, DAYSAHEAD=1, forecasting points OM/DM/Dm/EM (case matters: DM peak vs Dm trough; inspect exact source spellings). Pick latest valid forecast issue timestamp before target local day starts, after confirming timestamps are UTC convert to UK time; if duplicate timestamps disagree, reject group. Archive notes recovered timestamps can be later, so exclude unverifiable or post-target rows and record coverage. Use only actual-indicator A where present; do not mix forecasts into actual.

### Step 3
On non-DST date settlement period 1 ends 00:30 and 48 ends 24:00. Derive actual windows using published half-hour end assignments: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48. Before min/max require all expected actual periods for that window, otherwise mark incomplete. No midnight leakage from next date. Validate case/definitions against forecast metadata.

### Step 4
Create date × point calendar (30×4 = 120) and left join forecast/outturn aggregates on date and point. Use DuckDB count distinct, row counts, missing and duplicate quality ledger. Compute signed/absolute error only for comparable complete pairs, group by point and day, independently audit five actual extrema by inspecting constituent rows.

### Step 5
Run twice from frozen bytes; check unique keys and matching metrics. Export point validation, daily summary, point summary and quality ledger. Explain coverage limitations and no forecast training/no operational grid claims.


## 4. Completion checkpoint

One September target date has a documented forecast point and matching complete actual window; for EM use max ND across SP34–48, not one arbitrary half-hour.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
