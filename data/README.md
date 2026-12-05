# Data

Nothing in this folder except this README is committed to git: the files are large and publicly available.

## raw/

```
raw/
├── PRSA2017_Data_20130301-20170228.zip    the inner zip from UCI (notebook 01 reads this directly)
└── Individual/
    └── PRSA_Data_<Station>_20130301-20170228.csv   × 12, one per station
```

To get them:

1. Download the zip from https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data
2. It contains `PRSA2017_Data_20130301-20170228.zip`. Put that file in `data/raw/`.
3. Unzip it and put the 12 CSVs in `data/raw/Individual/`.

## processed/

- `Beijing_PM25_Combined.csv`: all 12 station files stacked into one table (420,768 rows), with an added `datetime` column. Same columns as the raw files plus `datetime`.

Anything you create from the data (cleaned tables, train/val/test splits, scaled arrays) goes here too.

## Columns

| Column | Meaning | Unit |
|---|---|---|
| No | row number (drop it) | |
| year, month, day, hour | timestamp parts | |
| PM2.5 | fine particulate matter: **the target** | µg/m³ |
| PM10, SO2, NO2, CO, O3 | other pollutants | µg/m³ |
| TEMP | temperature | °C |
| PRES | air pressure | hPa |
| DEWP | dew point | °C |
| RAIN | precipitation | mm |
| wd | wind direction (16 compass points, text) | |
| WSPM | wind speed | m/s |
| station | station name (12) | |
