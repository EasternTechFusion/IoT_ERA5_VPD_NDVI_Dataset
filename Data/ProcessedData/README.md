# ProcessedData

Hourly and daily data in local time (UTC+7), 13 December 2025 to 28 October 2026.

| File | Source | Rows | Time column | Time format |
|---|---|---|---|---|
| `DataIOT_Hourly.csv` | Station | 7,663 | `datetime` | `m/d/Y H:M` |
| `DataIOT_Daily.csv` | Station | 320 | `date` | `m/d/Y` |
| `ERA5Land_Hourly.csv` | ERA5-Land | 7,680 | `timestamp` | `YYYY-MM-DD HH:MM:SS` |
| `ERA5Land_Daily.csv` | ERA5-Land | 320 | `date` | `YYYY-MM-DD` |
| `ERA5_Hourly.csv` | ERA5 | 7,680 | `timestamp` | `YYYY-MM-DD HH:MM:SS` |
| `ERA5_Daily.csv` | ERA5 | 320 | `date` | `YYYY-MM-DD` |

Column definitions and units are in the [variable dictionary](../../README.md#variable-dictionary) of the main README.

## Before analysis

- Skip the delimiter-only lines at the end of the station files.
- Filter station hours with `n_obs` (the VPD comparison uses `n_obs >= 3`).
- Exclude the 13 station hours with `n_obs = 0` but a VPD value (16 Dec 2025 23:00 – 17 Dec 2025 09:00, and 10 Sep 2026 07:00–08:00).
- 104 station hours have no valid temperature, and 5 have a mean below 10 °C.
- Do not use station rain on 21, 27 and 28 Dec 2025 or from 11 Aug 2026.
- Station RH and illuminance appear limited by the sensors, which would bias VPD at humid times.
- 13 Dec 2025 is a partial station day. Reanalysis precipitation on 28 Oct 2026 (and ERA5-Land potential evaporation) sums 23 hours.
- ERA5-Land and ERA5 are not independent, and none of the three sources is ground truth.
