# ProcessedData

Hourly and daily data in local time (UTC+7), 13 December 2025 to 28 October 2026.

| File | Source | Rows | Time column | Time format |
|---|---|---|---|---|
| `DataIOT_Hourly.csv` | Station | 7,572 | `datetime` | `YYYY-MM-DD HH:MM:SS` |
| `DataIOT_Daily.csv` | Station | 319 | `date` | `YYYY-MM-DD` |
| `ERA5Land_Hourly.csv` | ERA5-Land | 7,680 | `timestamp` | `YYYY-MM-DD HH:MM:SS` |
| `ERA5Land_Daily.csv` | ERA5-Land | 320 | `date` | `YYYY-MM-DD` |
| `ERA5_Hourly.csv` | ERA5 | 7,680 | `timestamp` | `YYYY-MM-DD HH:MM:SS` |
| `ERA5_Daily.csv` | ERA5 | 320 | `date` | `YYYY-MM-DD` |

Column definitions and units are in the [variable dictionary](../../README.md#variable-dictionary) of the main README.

## Before analysis

- Station files are cleaned with `Code/IOT.py`: see the main README for the outlier rules.
- Air temperature and VPD are missing in 15 station hours and relative humidity in 2.
- Station rain is missing from 11 Aug 2026 15:00 onwards.
- Station RH and illuminance appear limited by the sensors, which would bias VPD at humid times.
- 13 Dec 2025 is a partial station day. Reanalysis precipitation on 28 Oct 2026 (and ERA5-Land potential evaporation) sums 23 hours.
- ERA5-Land and ERA5 are not independent, and none of the three sources is ground truth.
