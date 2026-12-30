# RawData

Data before cleaning or unit conversion.

| File | Source | Time step | Rows | Period |
|---|---|---|---|---|
| `RawData_IOT.csv` | IoT weather station | 20 min, 10 min, 5 s | 620,927 (non-blank) | 13 Dec 2025 17:50 – 28 Oct 2026 23:59 (local) |
| `RawData_ERA5Land.csv` | `ECMWF/ERA5_LAND/HOURLY` | Hourly | 7,680 | 12 Dec 2025 17:00 – 28 Oct 2026 16:00 (UTC) |
| `RawData_ERA5.csv` | `ECMWF/ERA5/HOURLY` | Hourly | 7,680 | 12 Dec 2025 17:00 – 28 Oct 2026 16:00 (UTC) |

## Notes

- The reanalysis files keep original units (K, J m⁻², m, m s⁻¹) and have both `time_utc` and `time_local` (UTC+7).
- `RawData_ERA5Land.csv` also has `longitude`, `latitude` (cell centre), wind components and potential evaporation.
- Retrieval point: 12.6494732° N, 102.2123655° E.
- The station logging interval changed on 2 March 2026 (about 10 min) and 11 August 2026 (nominal 5 s).
- `RawData_IOT.csv` contains blank or delimiter-only lines; skip blank rows.
- These files have not been quality controlled. For analysis, use [`../ProcessedData/`](../ProcessedData/).
