# IoT_ERA5_VPD_NDVI_Dataset

Hourly and daily vapor pressure deficit (VPD) from an IoT weather station and the ERA5-Land and ERA5 reanalyses, with NDVI of the same orchard.

Dataset accompanying the *Data in Brief* article **"Hourly and daily vapor pressure deficit dataset from an IoT weather
station and the ERA5 and ERA5-Land reanalyses for vegetation-index
studies"** (Mueanchamnong and Thongnim, Department of Mathematics, Faculty of Science, Burapha University, Thailand).

It contains paired hourly and daily data for one commercial durian orchard (about 7.2 ha) in Makham district, Chanthaburi province, Thailand, from four sources:

1. a ground-based **IoT meteorological station**,
2. **ERA5-Land** reanalysis (about 0.1° grid),
3. **ERA5** reanalysis (about 0.25° grid),
4. **NDVI** of the orchard from satellite images (table, RGB images and heatmaps).

**Period:** 13 December 2025 to 28 October 2026 (320 calendar days) for the station, ERA5-Land and ERA5. NDVI covers 13 December 2025 to 26 October 2026. All processed timestamps are local time (UTC+7).

> Neither the station nor the reanalyses should be treated as ground truth. ERA5-Land is driven by ERA5 atmospheric forcing, so the two reanalyses are **not independent**. See the article for the comparison and the limitations.

## Repository structure

```
.
├── Code/
│   ├── ERA5Land.py
│   ├── ERA5.py
│   ├── IOT.py
│   └── NDVI.py
├── Data/
│   ├── RawData/
│      ├── RawData_IOT.csv            station records as logged (before cleaning)
│      ├── RawData_ERA5Land.csv       ERA5-Land as retrieved (UTC, Kelvin, accumulations)
│      └── RawData_ERA5.csv           ERA5 as retrieved (UTC, Kelvin, accumulations)
│   ├── ProcessedData/
│       ├── DataIOT_Hourly.csv         cleaned, hourly station data
│       ├── DataIOT_Daily.csv          cleaned, daily station data
│       ├── ERA5Land_Hourly.csv        converted ERA5-Land, hourly
│       ├── ERA5Land_Daily.csv         daily ERA5-Land summaries
│       ├── ERA5_Hourly.csv            converted ERA5, hourly
│       └── ERA5_Daily.csv             daily ERA5 summaries
│   └── NDVI/
        ├── NDVI_Daily_Value.csv       mean NDVI and cloud percentage per satellite acquisition
        ├── RGB_NDVI/                  RGB composite of each acquisition (YYYY-MM-DD.png)
        └── Heatmap_NDVI/              NDVI heatmap of each acquisition (YYYY-MM-DD_NDVI.png)
```

CSV and PNG files are stored with **Git LFS** (see `.gitattributes`). Install Git LFS (`git lfs install`) before cloning, or download the files from the GitHub page; otherwise you get small text pointer files instead of data.

| File | Content | Resolution | Rows | Period (local time) |
|---|---|---|---|---|
| `RawData_IOT.csv` | Station records as logged | 20 min, 10 min, 5 s | 620,927 (non-blank) | 13 Dec 2025 17:50 – 28 Oct 2026 23:59 |
| `DataIOT_Hourly.csv` | Cleaned, aggregated station data | Hourly | 7,572 | 13 Dec 2025 17:00 – 28 Oct 2026 23:00 |
| `DataIOT_Daily.csv` | Cleaned, aggregated station data | Daily | 319 | 13 Dec 2025 – 28 Oct 2026 |
| `RawData_ERA5Land.csv` | ERA5-Land as retrieved | Hourly | 7,680 | 12 Dec 2025 17:00 – 28 Oct 2026 16:00 (UTC) |
| `ERA5Land_Hourly.csv` | Converted ERA5-Land, with RH and VPD | Hourly | 7,680 | 13 Dec 2025 00:00 – 28 Oct 2026 23:00 |
| `ERA5Land_Daily.csv` | Daily ERA5-Land summaries | Daily | 320 | 13 Dec 2025 – 28 Oct 2026 |
| `RawData_ERA5.csv` | ERA5 as retrieved | Hourly | 7,680 | 12 Dec 2025 17:00 – 28 Oct 2026 16:00 (UTC) |
| `ERA5_Hourly.csv` | Converted ERA5, with RH and VPD | Hourly | 7,680 | 13 Dec 2025 00:00 – 28 Oct 2026 23:00 |
| `ERA5_Daily.csv` | Daily ERA5 summaries | Daily | 320 | 13 Dec 2025 – 28 Oct 2026 |
| `NDVI_Daily_Value.csv` | Mean NDVI and cloud % per acquisition | 2–10 days (mostly 5) | 76 | 13 Dec 2025 – 26 Oct 2026 |
| `RGB_NDVI/`, `Heatmap_NDVI/` | PNG images, one per acquisition | per acquisition | 76 each | 13 Dec 2025 – 26 Oct 2026 |

`RawData_IOT.csv` contains 38,386 blank or delimiter-only lines. Skip blank rows when reading it.

## Variable dictionary

Saturation vapor pressure (kPa, T in °C): `e_s(T) = 0.6108 · exp(17.27 T / (T + 237.3))`.
VPD = `e_s(T) − e_a`, with `e_a = e_s(T_d)` for the reanalyses (dew point) and `e_a = e_s(T)·RH/100` for the station. For the reanalyses, relative humidity is limited to 0–100 % and negative VPD is set to 0.

### Station: `DataIOT_Hourly.csv` (`datetime`) and `DataIOT_Daily.csv` (`date`)

| Variable | Unit | Description |
|---|---|---|
| `datetime` / `date` | local time | Start of the hour / calendar day (format `YYYY-MM-DD HH:MM:SS` and `YYYY-MM-DD`) |
| `Temp(C)` | °C | Mean air temperature (hourly: of the cleaned records; daily: of the hourly values) |
| `Humid(%RH)` | % | Mean relative humidity (maximum about 82 %) |
| `Rain(mm)` | mm | Sum of rain in the period. Missing from 11 Aug 2026 15:00 onwards |
| `WindSpeed(m/s)` | m s⁻¹ | Mean wind speed (zero for the first 88.5 h) |
| `VPD(kpa)` | kPa | Mean of instantaneous device-reported VPD in the period |
| `Lux(klux)` | klux | Mean illuminance (maximum about 105 klux) |

Hourly values are means of the cleaned records in each hour (rain is summed); only hours in which the station sent data are listed. Daily values are means of the hourly values of the local day (daily rain is the sum of the hourly values).

Cleaning (`IOT.py`): raw readings outside 10–45 °C, 0–100 % RH, 0–50 mm rain per reading, 0–30 m s⁻¹ wind, 0–6 kPa VPD or 0–120 klux are set to missing; rain is set to missing from 11 Aug 2026 15:00; temperature and humidity are set to missing where either differs from its centred 2 h rolling median (at least 5 values) by more than 5 °C or 15 % RH; VPD is missing where temperature or humidity is missing. Records with duplicate timestamps are dropped and no values are imputed.

### ERA5-Land: `ERA5Land_Hourly.csv`

| Variable | Unit | Description |
|---|---|---|
| `timestamp`, `date_local`, `timestamp_utc` | local, local date, UTC | Hour label in UTC+7 (format `YYYY-MM-DD HH:MM:SS`), its date, and the same hour in UTC. Instantaneous variables are valid at the label; accumulated ones (radiation, precipitation, potential evaporation) refer to the preceding hour |
| `temperature_2m_c` | °C | 2 m air temperature |
| `dewpoint_temperature_2m_c` | °C | 2 m dew point |
| `relative_humidity` | % | `100·e_s(T_d)/e_s(T)` |
| `vpd_kpa` | kPa | `e_s(T) − e_s(T_d)` |
| `light_intensity_wm2` | W m⁻² | Downward surface solar radiation (hourly J m⁻² ÷ 3600; 133 slightly negative raw values set to 0) |
| `precip_mm` | mm | Hourly precipitation |
| `wind_speed_ms` | m s⁻¹ | 10 m wind speed from the u and v components |
| `volumetric_soil_water_layer_1` | m³ m⁻³ | Soil water, top layer (0–7 cm) |
| `pet_mm` | mm | Potential evaporation, sign reversed and values above 0 set to 0 |

### ERA5-Land: `ERA5Land_Daily.csv`

| Variable | Unit | Description |
|---|---|---|
| `date` | local date | Calendar day (format `YYYY-MM-DD`) |
| `tmean`, `tmax`, `tmin` | °C | Mean, maximum, minimum of hourly temperature |
| `rh_mean` | % | Mean hourly relative humidity |
| `vpd_mean`, `vpd_max` | kPa | Mean and maximum of hourly VPD |
| `wind_ms` | m s⁻¹ | Mean hourly 10 m wind speed |
| `soil_moisture_l1` | m³ m⁻³ | Daily mean top-layer soil water |
| `sw_mjm2` | MJ m⁻² d⁻¹ | Daily sum of downward solar radiation |
| `precip_mm`, `pet_mm` | mm d⁻¹ | Daily sums; day D covers the 01:00 to 00:00 (next day) labels |
| `par_mjm2` | MJ m⁻² d⁻¹ | Photosynthetically active radiation, 0.45 × `sw_mjm2` |

### ERA5: `ERA5_Hourly.csv` and `ERA5_Daily.csv`

Same definitions as ERA5-Land, with these differences: the hourly file holds `timestamp`, `date_local`, `timestamp_utc`, `temperature_2m_c`, `dewpoint_temperature_2m_c`, `relative_humidity`, `vpd_kpa`, `light_intensity_wm2`, `precip_mm` and `volumetric_soil_water_layer_1`. The daily file holds `date`, `tmean`, `tmax`, `tmin`, `rh_mean`, `vpd_mean`, `vpd_max`, `soil_moisture_l1`, `sw_mjm2`, `precip_mm` and `par_mjm2`. No wind or potential evaporation was retrieved. In 13 hours the dew point slightly exceeds the temperature; there `relative_humidity` is 100 % and `vpd_kpa` is 0.

### Raw reanalysis files

`RawData_ERA5Land.csv` and `RawData_ERA5.csv` keep the original units (K, J m⁻², m, m s⁻¹) with `time_utc` and `time_local`, and soil-water layer 1. `RawData_ERA5Land.csv` also holds the sampling coordinates (`longitude`, `latitude`, the center of the ERA5-Land cell), the wind components and the potential evaporation. The retrieved bands are listed in the scripts.

### NDVI: `NDVI_Daily_Value.csv`

| Variable | Description |
|---|---|
| `date` | Date and time of the acquisition, `d/m/Y, H:M:S` (about 03:44 in every row) |
| `ndvi_mean` | Mean NDVI of the orchard area (−0.05 to 0.75) |
| `cloud_pct` | Cloud percentage of the acquisition (0.15 to 100) |

Despite the file name this is **not a daily series**: acquisitions are 5 days apart in 49 of 75 intervals, 2 or 3 days apart in 25, and 10 days apart once (15 to 25 Aug 2026). Only 14 of the 76 acquisitions have cloud ≤ 20 %, all between 30 Dec 2025 and 12 Apr 2026. Each row has one RGB image and one heatmap, named by acquisition date. RGB images are 209 × 250 px, heatmaps 623 × 627 px with a fixed colour scale of 0 to 1.

## Code

The scripts were exported from Google Colab notebooks.

| Script | Does | Writes |
|---|---|---|
| `ERA5Land.py`, `ERA5.py` | Retrieve hourly data for one point from Google Earth Engine (`ECMWF/ERA5_LAND/HOURLY`, 11,132 m; `ECMWF/ERA5/HOURLY`, 27,830 m; `getRegion`, no interpolation), convert units, compute RH and VPD, daily summaries, plots, and the VPD comparison table (section 16) | `Data/RawData/RawData_*.csv`, `Data/ProcessedData/*_Hourly.csv`, `*_Daily.csv`, `Table_VPD.csv` (not stored here) |
| `IOT.py` | Read `RawData_IOT.csv` from Google Drive (`DRIVE_DIR`), remove outliers, aggregate to hourly and daily values, print the station VPD table and variable statistics, plot | `DataIOT_Hourly.csv`, `DataIOT_Daily.csv` in `DRIVE_DIR` |
| `NDVI.py` | Sentinel-2 (`COPERNICUS/S2_SR_HARMONIZED`) NDVI = (B8 − B4) / (B8 + B4) of the orchard: mean per scene, per-pixel values, RGB images and heatmaps, check against recomputed NDVI | `ndvi_output.csv` (same columns as `NDVI_Daily_Value.csv`), `ndvi_pixels_combined.csv`, `band_check_*.csv`, PNGs in Google Drive |

Retrieval point: **12.6494732° N, 102.2123655° E** (a vertex of the orchard polygon `aoi`), 13 Dec 2025 00:00 to 28 Oct 2026 23:00 local time (`Asia/Bangkok`).

The comparison table pairs station and reanalysis VPD at the same hour label, defines day as 06:00–17:00 hour labels, and uses days with at least 18 paired hours. The VPD table in `IOT.py` is station-only (no pairing).

**Running:** Python 3 with `pandas`, `numpy`, `matplotlib`; plus `earthengine-api` and `seaborn` (ERA5 scripts) or `earthengine-api`, `requests`, `pillow` (`NDVI.py`). Use your own Earth Engine account and Cloud project (`PROJECT` / `PROJECT_ID`). The ERA5 scripts read and write paths starting with `Data/`, so run them from the folder containing this repository's `Data/`, or edit the path constants. `IOT.py` and `NDVI.py` use Google Drive paths (`DRIVE_DIR`, `RGB_DIR`, `HEATMAP_DIR`, `PIXEL_DIR`); change them to run elsewhere. Copy the station files written by `IOT.py` to `Data/ProcessedData/` before running the ERA5 scripts.

## Data quality and known issues

- Station logging changed from about 20 min to about 10 min (from 2 Mar 2026) and to a nominal 5 s (from 11 Aug 2026), so hourly and daily values rest on very different numbers of records.
- Station hourly file: air temperature and VPD are missing in 15 hours and relative humidity in 2.
- Station rain is missing from 11 Aug 2026 15:00 (78 days in the daily file); use ERA5-Land precipitation then.
- Station RH (about 82 % maximum) and illuminance (about 105 klux maximum) appear limited by the sensors, which would bias station VPD at humid times.
- 13 Dec 2025 is a partial station day (first record 17:50). On 28 Oct 2026 the daily precipitation and potential evaporation are sums of 23 hourly values, because the files end at the 23:00 label. The daily files have no completeness flag.
- Date formats differ between files (`YYYY-MM-DD` for the station, ERA5-Land and ERA5; `d/m/Y` with time for NDVI).
- The last NDVI acquisition (26 Oct 2026) is 2 days before the end of the VPD record.
- One site and under one year of data: seasonal and inter-annual behavior cannot be assessed.

Full details, quality-control steps and the technical validation (mean VPD of the three sources) are in the article.

## Reading the data

```python
import pandas as pd

iot = pd.read_csv("ProcessedData/DataIOT_Hourly.csv", encoding="utf-8-sig")
iot["datetime"] = pd.to_datetime(iot["datetime"], format="%Y-%m-%d %H:%M:%S")

era5l = pd.read_csv("ProcessedData/ERA5Land_Hourly.csv", encoding="utf-8-sig")
era5l["timestamp"] = pd.to_datetime(era5l["timestamp"])

era5 = pd.read_csv("ProcessedData/ERA5_Hourly.csv", encoding="utf-8-sig")
era5["timestamp"] = pd.to_datetime(era5["timestamp"])

ndvi = pd.read_csv("NDVI/NDVI_Daily_Value.csv", encoding="utf-8-sig")
ndvi["date"] = pd.to_datetime(ndvi["date"], format="%d/%m/%Y, %H:%M:%S")
```

## Licence, citation and contact


- Corresponding author: Pattharaporn Thongnim, pattharaporn@buu.ac.th. First author: Sueppong Mueanchamnong, sueppong.mu@buu.ac.th.
