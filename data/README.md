# Data acquisition — MTL-SOLO-DE-067

1. **[NESO Historic Day Ahead Demand Forecasts](https://www.neso.energy/data-portal/1-day-ahead-demand-forecast)** — Select Historic Day Ahead Demand Forecasts CSV (not live forecast); use Download or CKAN metadata https://api.neso.energy/api/3/action/datapackage_show?id=1-day-ahead-demand-forecast ; inspect target time, issue date/version, units and demand definition.
   - Rights: NESO Open Data Licence https://www.neso.energy/data-portal/neso-open-licence ; credit NESO.
2. **[NESO Historic Demand Data](https://www.neso.energy/data-portal/historic-demand-data)** — Select Historic Demand Data 2026 CSV: https://api.neso.energy/dataset/8f2fe0af-871c-488d-8bad-960426f24601/resource/8a4a771c-3929-4e56-93ad-cdf13219dea5/download/demanddataupdate_2026.csv ; note retrospective revisions and ~21 day lag.
   - Rights: NESO Open Data Licence as above.

## Data grain and expected fields
Forecast issue date/time (if published), target date/period or datetime, forecast national demand MW, actual settlement date/period and National Demand MW; source timestamps and version. Verify meaning and time zone from metadata.

One fully published 2026 month, suggest September 2026 (no DST clock change); one matching national demand definition (ND, not TSD); select a single day-ahead forecast vintage per target settlement period, document published issue semantics.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).
