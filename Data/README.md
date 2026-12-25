# Data

Data for one durian orchard in Makham district, Chanthaburi, Thailand, from 13 December 2025.

| Folder | Content |
|---|---|
| [`RawData/`](RawData/) | Station records as logged, and ERA5-Land and ERA5 as retrieved |
| [`ProcessedData/`](ProcessedData/) | Hourly and daily station and reanalysis data |
| [`NDVI/`](NDVI/) | NDVI table, RGB images and heatmaps |

Flow: `RawData/` → `ProcessedData/`. NDVI is retrieved separately with `Code/NDVI.py`. No script in this repository produces the processed station files from the raw station file.

CSV and PNG files are stored with **Git LFS**. If a file holds only a few lines starting with `version https://git-lfs...`, run `git lfs pull` in a clone, or download the file from GitHub.

## Reading the data

Run from this folder:

```python
import pandas as pd

iot = pd.read_csv("ProcessedData/DataIOT_Hourly.csv", encoding="utf-8-sig").dropna(how="all")
iot["datetime"] = pd.to_datetime(iot["datetime"], format="%m/%d/%Y %H:%M")

era5l = pd.read_csv("ProcessedData/ERA5Land_Hourly.csv", encoding="utf-8-sig")
era5l["timestamp"] = pd.to_datetime(era5l["timestamp"])

ndvi = pd.read_csv("NDVI/NDVI_Daily_Value.csv", encoding="utf-8-sig")
ndvi["date"] = pd.to_datetime(ndvi["date"], format="%d/%m/%Y, %H:%M:%S")
```
