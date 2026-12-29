# Data guide

What each data file holds, what creates it, and the traps to avoid. Everything is in `data/`, which is never committed.

## Files

| File | Created by | Contents |
|---|---|---|
| `data/raw/PRICE_AND_DEMAND_<YYYYMM>_SA1.csv` | `scripts/download_prices.py` | AEMO 5-minute prices and demand, one file per month, Nov 2023 to Oct 2025 |
| `data/weather/<location>.csv` | `scripts/download_weather.py` | Hourly day-ahead weather forecasts for `adelaide`, `snowtown` and `hallett`, Jan 2024 to Oct 2025 |
| `data/processed/weather.csv` | `notebooks/03_weather.ipynb` | The three weather files joined and lined up with the 5-minute prices, from 17 Feb 2024 |

The model and its forecasts aren't saved yet. M3 step 5 will save the validation forecasts.

## Columns

**Prices (`data/raw/`)**

| Column | Meaning |
|---|---|
| `REGION` | Always `SA1` |
| `SETTLEMENTDATE` | End of the 5-minute interval, market time (UTC+10) |
| `TOTALDEMAND` | Demand, MW |
| `RRP` | Price, AUD/MWh. This is what we forecast |
| `PERIODTYPE` | `TRADE` in the rows checked so far. Not used |

**Weather**

| Variable | Unit |
|---|---|
| `temperature_2m` | Degrees C |
| `wind_speed_100m` (`windspeed_100m` in the hourly files) | km/h |
| `shortwave_radiation` (solar) | W/m2 |
| `cloud_cover` | % |

- Hourly files: columns end in `_previous_day1`, and the time column is `time`.
- Processed file: columns are `<location>_<variable>`, for example `snowtown_wind_speed_100m`, and the time column is `SETTLEMENTDATE`. Values between hours are interpolated.

## Traps
- **Midnight belongs to the day before.** Timestamps mark the end of an interval, so 00:00 on 2 May is the last interval of 1 May. Subtract 5 minutes before taking the date. A full day runs from 00:05 to 00:00 and has 288 intervals.
- **Date slicing is off by one interval.** `df.loc["2025-05-01"]` includes 00:00 (the day before) and misses the last interval of 1 May.
- **Market time isn't Adelaide time.** Adelaide is 30 minutes behind in winter and 30 minutes ahead during daylight saving.
- **MW isn't MWh.** For one 5-minute interval, MWh = MW / 12.
- **Early weather is missing.** Wind starts on 16 Feb 2024, so modelling data starts on 17 Feb 2024.
- **The test period is locked.** Don't explore 1 Aug to 31 Oct 2025, even though the files are there.
