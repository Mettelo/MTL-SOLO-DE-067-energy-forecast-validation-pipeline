# Data acquisition — MTL-SOLO-DE-067

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast) from the resource page https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts ; metadata confirms forecast cardinal points, not full half-hourly forecasts.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

## Data grain and expected fields
Forecast DAYSAHEAD, TARGETDATE, FORECASTDEMAND (MW), F_Point, FORECAST_TIMESTAMP, CP_ST_TIME/CP_END_TIME; outturn SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND (MW), FORECAST_ACTUAL_INDICATOR. Verify actual labels, issue timezone and exact case from source metadata.

September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[Historic day-ahead forecast resource](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)** — Click Download (CSV); use metadata first to inspect exact fields. Archive updated, freeze actual file.
- **[Forecast first-five API sample](https://api.neso.energy/api/3/action/datastore_search?resource_id=9847e7bb-986e-49be-8138-717b25933fbb&limit=5)** — Publisher API example for inspecting fields without full archive.
- **[2026 actual demand CSV](https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv)** — Download historical actual outturn, record revision.
- **[Actual demand metadata and API](https://www.neso.energy/data-portal/historic-demand-data/historic_demand_data_2026)** — Read definitions of SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND and FORECAST_ACTUAL_INDICATOR.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
