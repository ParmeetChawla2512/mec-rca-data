# MEC RCA practice API (synthetic)

Base URL: https://raw.githubusercontent.com/<user>/mec-rca-data/main/api/v1/

- `manifest.json` lists every file with its expected row_count (and value sums).
- Each table is served as gzipped newline-delimited JSON, one file per IST month (`YYYY-MM.ndjson.gz`) or `all.ndjson.gz`.
- All timestamps are UTC (ISO 8601, `Z`). Business dates are IST.
- Data is fully synthetic.
