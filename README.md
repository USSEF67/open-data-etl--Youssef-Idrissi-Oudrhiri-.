# Open Data ETL Mini-Project: Daily Weather Summary

## Data Source
- **Source:** [Open-Meteo Forecast API](https://open-meteo.com/) (public REST API, no API key required)
- **Endpoint:** `https://api.open-meteo.com/v1/forecast`

## ETL Steps
1. **Extract:** Fetch hourly weather variables (`temperature_2m`, `relative_humidity_2m`, `precipitation`, `wind_speed_10m`) from Open-Meteo and save a raw snapshot to `data/raw/open_meteo_raw.json`.
2. **Transform:** Convert timestamps to dates, compute `temp_f` and `is_rainy`, aggregate hourly rows into daily metrics, round decimals, and sort chronologically by `date`.
3. **Load:** Save the cleaned summary table to `data/processed/output.csv`.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run all cells in the notebook (or execute the script).
3. Verify that `data/processed/output.csv` is created.
