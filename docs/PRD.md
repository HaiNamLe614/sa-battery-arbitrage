# PRD: SA Battery Arbitrage

## Summary
A system that forecasts tomorrow's South Australian electricity prices, plans when a grid battery should charge and discharge, and gives the battery analyst an AI copilot that explains the plan and answers questions about it in plain English.

## Problem
South Australian wholesale prices are negative about a third of the time and can spike above 10,000 AUD/MWh. A battery earns money by charging when prices are low and discharging when they're high, but it has to plan before it knows the prices.

The analyst running the battery needs three things: a good forecast, a sensible schedule, and an understanding of *why* the plan looks the way it does, so they can trust it or override it.

## User
**Battery operations analyst** at a small SA battery owner, running one 1 MW / 2 MWh battery.

Their morning questions:
1. What's the price forecast for tomorrow, and how confident should I be?
2. What should the battery do tomorrow, and how much should that earn?
3. Why does the plan look like this? (e.g. "the evening looks expensive because the wind forecast is low")
4. How did yesterday's plan actually go?
5. What if I change something? (e.g. "what if I keep 20% charge in reserve?")

## Solution overview
| Component | What it does | Answers question |
|---|---|---|
| Forecasting model | LightGBM predicts all 288 five-minute prices for tomorrow | 1 |
| Optimiser | Linear program that schedules charging and discharging within the battery's limits | 2, 5 |
| Daily pipeline | Fetches prices and weather, forecasts, optimises, stores results | 4 |
| API | Serves forecasts, schedules and performance as typed endpoints | 1, 2, 4 |
| Analyst copilot | LLM agent that answers questions by calling the API and optimiser as tools | 3, 5 |
| Dashboard | Streamlit page with the forecast, the schedule and a chat with the copilot | all |
| Monitoring | Scores each day's forecast once actual prices arrive, alerts on drift or pipeline failure | 1, 4 |
| Retraining | Scheduled job that retrains on new data and only promotes a model that beats the live one | 1 |

## Success metrics
| Area | Metric | Target | Status |
|---|---|---|---|
| Forecast | MAE on the locked test period vs the 7-day median baseline | At least 15% better | Done: 34% better (38.8 vs 58.4) |
| Schedule | Revenue on the test period vs a simple rule (charge 10:00 to 14:00, discharge 17:00 to 21:00) | Beat the rule, and report % of perfect-foresight revenue | Not started |
| Copilot | Accuracy on an eval set of about 30 analyst questions | At least 90% correct, and zero made-up numbers | Not started |
| Pipeline | Daily run completes without manual work | 7 days in a row | Not started |
| Reviewability | Fresh clone to running demo | One command | Not started |
| Monitoring | Alert fires when 7-day rolling MAE is 25% worse than the test MAE, or a daily run fails | Tested by simulating both | Not started |
| Retraining | Monthly retrain, promoted only if validation MAE improves | Every promotion logged in MLflow | Not started |
| End to end | Analyst opens the dashboard and sees today's forecast, schedule and copilot with no manual steps | 7 days in a row | Not started |

## Scope
**In scope**
- SA1 region, 5-minute prices, day-ahead forecasts issued at midnight
- One battery with fixed specs (see assumptions)
- Read-only copilot: it explains, compares and runs what-if scenarios, but never changes the real schedule

**Out of scope (for now)**
- Live trading or bidding into the market
- Other NEM regions and FCAS markets
- Intraday rebidding
- The copilot taking actions on its own

## Milestones
| Milestone | Deliverable | Status |
|---|---|---|
| M0 | Data exploration | Done |
| M1 | Baseline forecasts and the number to beat | Done |
| M2 | LightGBM forecast with day-ahead weather | Done |
| M3 | Battery optimiser and revenue backtest | Next |
| M4 | Python package, tests and CI | |
| M5 | Daily pipeline, Postgres, MLflow, Docker Compose, daily forecast scoring and alerts, monthly retraining with promotion check | |
| M6 | FastAPI service | |
| M7 | Analyst copilot with tool calling and evals | |
| M8 | Streamlit dashboard and AWS deployment | |

## Copilot design
**Tools** (thin wrappers over the API and optimiser):
- `get_forecast(date)`: the 288 forecast prices and summary stats
- `get_schedule(date)`: the planned charge/discharge schedule and expected revenue
- `get_weather_forecast(date)`: the weather features behind the forecast
- `get_performance(date)`: actual vs planned revenue for a past day
- `run_what_if(date, reserve_pct, max_cycles)`: re-runs the optimiser with different constraints

**Rules**
- Every number in an answer must come from a tool result
- If a question can't be answered with the tools, say so instead of guessing
- Explanations point to the data behind them (e.g. the wind forecast for 17:00 to 20:00)

**Evals**
- About 30 realistic analyst questions with known correct answers
- Checks: right tools called, numbers match tool output, refuses out-of-scope questions
- Runs in CI so prompt or model changes can't silently break it

## Monitoring and retraining design
**Daily scoring**
- Once a day's actual prices arrive, compare them with that day's forecast and store MAE (overall, normal, spike)
- Also store the schedule's actual revenue vs the revenue it expected

**Alerts**
- 7-day rolling MAE more than 25% worse than the test-period MAE (38.8)
- A daily run fails or produces no forecast
- Input data is missing or late (no new AEMO or weather data)
- Start with a simple channel (email or a log the dashboard shows), not a full monitoring stack

**Retraining**
- Monthly, on all data up to the most recent complete month
- Validation is the latest 3 months, so the comparison is always on recent data
- The new model replaces the live one only if its validation MAE is lower
- Every run, promoted or not, is logged in MLflow with its scores and data range

## Non-functional requirements
- Reproducible: anyone can clone the repo and recreate every result
- No leakage: every forecast feature uses only information known at midnight before the trading day
- Tested: features, evaluation, optimiser and copilot tools have unit tests that run in CI
- Cheap: AWS costs under about 20 AUD a month, with a billing alarm

## Assumptions
- Battery: 1 MW power, 2 MWh energy, 90% round-trip efficiency, at most one full cycle per day
- The battery is a price-taker, so its trades don't move the market price
- A "previous day 1" weather forecast is close to what would be known at midnight

## Tech stack
| Area | Choice | Why |
|---|---|---|
| Language and env | Python 3.12, uv | Standard for ML, fast dependency management |
| Data and modelling | pandas, LightGBM | Strong on tabular data, handles missing values |
| Optimisation | cvxpy | Clear way to write the battery problem as a linear program |
| LLM | Claude API with tool use | Tool calling is the core of the copilot |
| Quality | pytest, ruff, GitHub Actions | Tests, evals and linting on every push |
| Experiment tracking | MLflow | Model versions and scores |
| Storage | Postgres | Forecasts, schedules and outcomes |
| API | FastAPI, Pydantic | Typed endpoints, which also become the copilot's tools |
| Dashboard | Streamlit | Analyst view and chat without front-end work |
| Deploy | Docker, AWS | Containerised pipeline, API and dashboard |

## Risks
- **Spikes:** the forecast rarely predicts them, and they drive a lot of battery revenue
- **Seasonality:** not yet tested on a summer with heatwaves
- **Copilot hallucination:** mitigated by tool-only numbers and the eval suite
- **Scope creep:** infrastructure could take longer than the ML and AI work, so each milestone is timeboxed

## Open questions
- Should the optimiser account for forecast uncertainty, or use the point forecast only?
- Is a separate spike-probability model worth building?
- How often should the model retrain?
