# Source register — MTL-SOLO-DE-067

Publisher-listed sources reviewed 30 December 2026. Actual access and rights at download require participant confirmation. No raw bytes are bundled or represented as verified.

| Dataset | Publisher locator | File selection | Rights and attribution |
|---|---|---|---|
| NESO Historic Day Ahead Demand Forecasts | https://www.neso.energy/data-portal/1-day-ahead-demand-forecast | Select Historic Day Ahead Demand Forecasts CSV (not live forecast) from the resource page https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts ; metadata confirms forecast cardinal points, not full half-hourly forecasts. | NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO. |
| NESO Historic Demand Data | https://www.neso.energy/data-portal/historic-demand-data | Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag. | NESO Open Data Licence as above. |

Scope: September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point.

Original data is not Mettelo-owned. Mettelo and participants must satisfy attribution, applicable share-alike and any third-party terms; avoid posting raw files unless cleared. Record actual version/hash in manifest.


### Direct access and exact file selection

- **[Historic day-ahead forecast resource](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast/historic_day_ahead_demand_forecasts)** — Click Download (CSV); use metadata first to inspect exact fields. Archive updated, freeze actual file.
- **[Forecast first-five API sample](https://api.neso.energy/api/3/action/datastore_search?resource_id=9847e7bb-986e-49be-8138-717b25933fbb&limit=5)** — Publisher API example for inspecting fields without full archive.
- **[2026 actual demand CSV](https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv)** — Download historical actual outturn, record revision.
- **[Actual demand metadata and API](https://www.neso.energy/data-portal/historic-demand-data/historic_demand_data_2026)** — Read definitions of SETTLEMENT_DATE, SETTLEMENT_PERIOD, ND and FORECAST_ACTUAL_INDICATOR.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
