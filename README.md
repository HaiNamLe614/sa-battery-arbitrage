# SA Tomorrow

Forecasting tomorrow's South Australian electricity prices, planning when a
grid battery should charge and discharge, and showing every day how accurate
the forecast was. Built on public AEMO market data.

See [docs/PRD.md](docs/PRD.md) for who this is for, the scope and the tech stack.

## Goals
- Forecast SA1 5-minute prices 24 hours ahead and beat a naive baseline
- Produce a battery charge/discharge plan and compare its revenue with a simple rule and perfect foresight
- Publish a public page that updates itself daily and shows the forecast's real track record
- Add an AI copilot that explains the plan using the forecast and optimiser as tools

## Non-goals (for now)
- Live trading or bidding into the market
- Regions other than SA1
- Frequency control (FCAS) markets

## Status
M2 complete: LightGBM forecast beats the baseline by 34%. M3, the battery optimiser, is in progress. The public page ships at M5.

## Data
- AEMO aggregated price and demand data for SA1, 5-minute intervals, Nov 2023 to Oct 2025
- 210,528 intervals, with no missing or duplicated timestamps
- Timestamps are AEMO market time (UTC+10, no daylight saving) and mark the end of each interval
- Day-ahead weather forecasts from Open-Meteo's Previous Runs API for Adelaide, Snowtown and Hallett, available from Feb 2024
- Data isn't stored in the repo. To recreate it:
  1. Run `uv run scripts/download_prices.py` and `uv run scripts/download_weather.py`
  2. Run `notebooks/03_weather.ipynb`, which creates the `data/processed/weather.csv` file that notebook 04 needs
- Files, columns and units are described in [docs/data.md](docs/data.md)

## M0: Data exploration
Notebook: `notebooks/01_spike.ipynb`

All prices in AUD/MWh.

- Prices were negative about a third of the time in Aug to Oct 2025, mostly around -10 to -20, because wind and solar bid below zero.
- Spikes are rare but extreme. The 99th percentile is 300 but the max in the sample was 14,500.
- There's a clear daily pattern. Prices are lowest around 13:00 (median -14) and highest around 18:00 (median 135), so a battery has a reliable charge/discharge window.

## M1: Baseline forecast
Notebook: `notebooks/02_baseline.ipynb`

**Task:** every day at midnight, forecast all 288 five-minute prices for the next 24 hours.

**Test period:** 1 Aug to 31 Oct 2025, locked and never used for tuning.

**Metric:** MAE in AUD/MWh, reported overall, for normal intervals, and for spikes (price above 300).

| Baseline | MAE | MAE normal | MAE spike |
|---|---|---|---|
| Same time yesterday | 64.0 | 61.5 | 319.2 |
| Same time last week | 80.3 | 77.4 | 374.5 |
| Median of last 7 days | **58.4** | **55.3** | 370.5 |

The 7-day median is the best baseline, so **the number to beat is an MAE of 58.4.**

What I learned:
- The baseline gets the midday solar trough right almost every day.
- Most of the error comes from evenings. Either wind covers demand and prices stay near 0, or it doesn't and they jump past 100. The baseline averages the two, so it's wrong either way.
- Spikes only add about 4 to the overall MAE, so better forecasts on normal days matter more than chasing spikes.
- Same time yesterday is better on spikes than the median, which suggests spikes come in runs.

## M2: Forecasting model
Notebooks: `notebooks/03_weather.ipynb`, `notebooks/04.model.ipynb`

**Weather data:** I used day-ahead forecasts ("previous day 1"), not actual weather, since that's what would really be known at midnight. Evening prices drop steadily as the wind forecast rises: median 189 on the calmest 25% of evenings vs 81 on the windiest 25%.

**Features:** calendar (time of day, day of week, month, SA public holidays), price and demand from yesterday and last week, yesterday's price summary, and wind, solar, cloud and temperature forecasts. Every feature is known at midnight before the day being forecast.

**Model:** LightGBM with an L1 (MAE) objective, trained on Feb 2024 to Apr 2025, with early stopping on May to Jul 2025.

| | Baseline (median_7d) | LightGBM | Improvement |
|---|---|---|---|
| MAE overall | 58.4 | **38.8** | 34% |
| MAE normal | 55.3 | **36.1** | 35% |
| MAE spike | 370.5 | **307.8** | 17% |

What I learned:
- The model starts from the usual daily shape (the baselines are its top features) and adjusts it using the weather.
- It correctly predicts the windy evenings the baseline got wrong, where prices stay near 0 instead of rising.
- The biggest remaining errors are the morning and evening ramps, and spikes.

Limitations:
- Spikes are still badly predicted. An MAE objective aims for the typical price, so the model rarely predicts one.
- Validation was winter and test was spring, so it hasn't been tested on a summer with heatwaves.
- Only about 14 months of training data, because the weather forecast archive starts in Feb 2024.

## Roadmap
- [x] M0: Setup and data exploration
- [x] M1: Baseline forecast
- [x] M2: Forecasting model with weather features
- [ ] M3: Battery optimiser and revenue backtest
- [ ] M4: Package, tests and CI
- [ ] M5: Ship v1: daily pipeline and public page
- [ ] M6: Monitoring, MLflow and monthly retraining
- [ ] M7: FastAPI and AI copilot with evals
- [ ] M8: Explainers, polish, optional AWS

## Data sources
Price and demand data from AEMO (NEMWeb). Weather forecasts from Open-Meteo. This project is not affiliated with AEMO.
