# Code

Scripts that retrieve, convert and plot the data. They were exported from Google Colab notebooks.

| Script | Purpose | Input | Output |
|---|---|---|---|
| `ERA5Land.py` | Retrieve ERA5-Land from Google Earth Engine, convert units, compute RH and VPD, summarise by day, plot | Earth Engine: station hourly CSV for the VPD table | `RawData_ERA5Land.csv`, `.meta.json`, `ERA5Land_Hourly.csv`, `ERA5Land_Daily.csv`, `Table_VPD.csv` |
| `ERA5.py` | Same pipeline for ERA5 (no wind or potential evaporation) | As above | `RawData_ERA5.csv`, `.meta.json`, `ERA5_Hourly.csv`, `ERA5_Daily.csv`, `Table_VPD.csv` |
| `IOT.py` | Clean and aggregate station data: VPD table, statistics and plots | `RawData_IOT.csv` from Google Drive | `DataIOT_Hourly.csv`, `DataIOT_Daily.csv`, screen output |
| `NDVI.py` | Sentinel-2 NDVI, RGB images, heatmaps, pixel checks | Earth Engine | `ndvi_output.csv`, `ndvi_pixels_combined.csv`, `band_check_*.csv`, PNG images |

`.meta.json` and `Table_VPD.csv` are not stored in this repository. `.meta.json` is written only when data are downloaded.

## Requirements

- Python 3 with `pandas`, `numpy`, `matplotlib`
- ERA5 scripts: `earthengine-api`, `seaborn`
- `NDVI.py`: `earthengine-api`, `requests`, `pillow`
- A Google Earth Engine account and a Cloud project (not needed for `IOT.py`)

`IOT.py` and `NDVI.py` import `google.colab`, so they need Colab unless you edit them.

## Before running

| Script | Edit |
|---|---|
| `ERA5Land.py`, `ERA5.py` | `PROJECT`: date range and file paths if needed |
| `IOT.py` | `DRIVE_DIR` |
| `NDVI.py` | `PROJECT_ID`, `RGB_DIR`, `HEATMAP_DIR`, `PIXEL_DIR` |

Run the ERA5 scripts from the repository root, because their paths start with `Data/`:

```bash
python Code/ERA5Land.py
python Code/ERA5.py
```

Notes:

- The ERA5 scripts reuse an existing raw file if it covers the requested period. Set `FORCE_DOWNLOAD = True` to download again.
- The VPD comparison table skips any source whose hourly file is missing.
- Running the scripts overwrites the CSV files of the same name. Keep a copy of the published data.
