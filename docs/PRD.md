# PRD: SA Tomorrow

## Summary
A public web page, updated every day without manual work, that forecasts tomorrow's South Australian electricity prices, shows how a grid battery should charge and discharge, and holds itself accountable by showing yesterday's forecast next to what actually happened. Later, an AI copilot answers questions about the plan in plain English.

## Problem
South Australian wholesale prices are often negative (34% of intervals in Aug to Oct 2025, 19% in May to Jul 2025) and can spike above 10,000 AUD/MWh. A battery earns money by charging when prices are low and discharging when they're high, but it has to plan before it knows the prices.

Public grid dashboards show what is happening now. Very few show what is likely to happen tomorrow, and almost none show how accurate their own forecasts have been.

## Users
**Primary: battery operations analyst** at a small SA battery owner, running one 1 MW / 2 MWh battery. Each morning they want to know:
1. What's the price forecast for tomorrow, and how much should I trust it?
2. What should the battery do tomorrow, and how much should that earn?
3. Why does the plan look like this? (e.g. "the evening looks expensive because the wind forecast is low")
4. How did yesterday's forecast and plan actually go?
5. What if I change something? (e.g. "what if I keep 20% charge in reserve?")

**Secondary: the public.** Anyone curious about SA's grid can open the page, no login, and understand it from short plain-English explainers.

## Main deliverable: the public page
| Section | What it shows | Answers |
|---|---|---|
| Tomorrow | 5-minute price forecast for SA, with the cheapest and most expensive windows marked | 1 |
| Battery plan | Charge/discharge schedule for tomorrow and the expected revenue | 2 |
| Yesterday | Forecast vs actual prices, and the plan's expected vs actual revenue | 4 |
| Track record | Rolling 7 and 30-day MAE vs the 7-day median baseline | 1 |
| Explainers | Short notes: why prices go negative, why wind matters in the evening, how the battery decides | public |
| Ask the copilot | Chat that answers questions using the forecast, plan and optimiser as tools (added in M7) | 3, 5 |

Design principles: public URL, no login, updates itself, readable by a non-expert in under a minute.

## Behind the page
| Component | What it does |
|---|---|
| Forecasting model | LightGBM predicts all 288 five-minute prices for tomorrow |
| Optimiser | Linear program that schedules the battery within its limits |
| Daily pipeline | Fetches prices and weather, scores yesterday, forecasts, optimises, stores results |
| Monitoring | Scores each forecast once actual prices are published, alerts on drift, failures or late data |
| Retraining | Monthly retrain, promoted only if it beats the live model on validation |
| Copilot | LLM agent that answers questions by calling the forecast, plan and optimiser as tools |

## Success metrics
| Area | Metric | Target | Status |
|---|---|---|---|
| Forecast | MAE on the locked test period vs the 7-day median baseline | At least 15% better | Done: 34% better (38.8 vs 58.4) |
| Schedule | Test-period revenue vs a simple rule (charge 10:00 to 14:00, discharge 17:00 to 21:00) | Beat the rule, report % of perfect-foresight revenue | In progress (M3) |
| Shipped | Public page updates itself with no manual steps | 7 days in a row | Not started |
| Live accuracy | 30-day rolling MAE on the public page | Within 25% of the test MAE | Not started |
| Monitoring | Alert fires on drift, a failed run or missing data | Tested by simulating each | Not started |
| Copilot | Accuracy on an eval set of about 30 analyst questions | At least 90% correct, zero made-up numbers | Not started |
| Reviewability | Fresh clone to running locally | One command | Not started |

## Milestones
| Milestone | Deliverable | Status |
|---|---|---|
| M0 | Data exploration | Done |
| M1 | Baseline forecasts and the number to beat | Done |
| M2 | LightGBM forecast with day-ahead weather | Done |
| M3 | Battery optimiser and revenue backtest | In progress |
| M4 | Python package, tests and CI | |
| **M5** | **Ship v1:** daily pipeline on a schedule, Postgres, public page with Tomorrow, Battery plan, Yesterday and Track record | |
| M6 | Monitoring alerts, MLflow, monthly retraining with promotion check | |
| M7 | FastAPI service and the copilot with tool calling and evals, added to the page | |
| M8 | Explainers, polish, optional move to AWS | |

v1 ships at M5. Every milestone after that improves something people can already see.

## Monitoring and retraining design
**Daily scoring**
- Once a day's actual prices are published, compare them with that day's forecast and store MAE (overall, normal, spike)
- Also store the plan's actual revenue vs the revenue it expected

**Alerts**
- 7-day rolling MAE more than 25% worse than the test-period MAE (38.8)
- A daily run fails or produces no forecast
- Input data is missing or late
- Start with a simple channel (email, or a status line on the page)

**Retraining**
- Monthly, on all data up to the most recent complete month
- Validation is the latest 3 months
- The new model goes live only if its validation MAE is lower
- Every run, promoted or not, is logged in MLflow with its scores and data range

## Copilot design
**Tools:**
- `get_forecast(date)`: the 288 forecast prices and summary stats
- `get_schedule(date)`: the battery plan and expected revenue
- `get_weather_forecast(date)`: the weather features behind the forecast
- `get_performance(date)`: actual vs planned revenue and forecast error for a past day
- `run_what_if(date, reserve_pct, max_cycles)`: re-runs the optimiser with different constraints

**Rules:**
- Every number in an answer must come from a tool result
- If the tools can't answer a question, say so instead of guessing
- Read-only: it explains and runs what-ifs, but never changes the published plan

**Evals:**
- About 30 realistic analyst questions with known answers
- Checks: right tools called, numbers match tool output, out-of-scope questions refused
- Runs in CI

## Scope
**In scope:** SA1 only, day-ahead forecasts issued at midnight, one battery with fixed specs, a public read-only page.

**Out of scope (for now):** live trading or bidding, other NEM regions, FCAS markets, intraday rebidding, a real-time "what's happening now" view, user accounts.

## Non-functional requirements
- Reproducible: anyone can clone the repo and recreate every result
- No leakage: every forecast feature uses only information known at midnight before the trading day
- Tested: features, evaluation, optimiser and copilot tools have unit tests that run in CI
- Free to run: everything fits in free tiers, apart from small copilot API costs
- Honest: the page always shows the model's real track record, good or bad
- Data credit: AEMO and Open-Meteo are credited on the page, and the page says it isn't affiliated with AEMO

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
| Scheduling | GitHub Actions (cron) | Free, runs the daily pipeline next to the code |
| Storage | Postgres (Neon or Supabase free tier) | Forecasts, plans, actuals and scores |
| Public page | Streamlit Community Cloud | Free public URL, all Python, no front-end work |
| Experiment tracking | MLflow | Model versions and scores |
| API | FastAPI, Pydantic | Typed endpoints that also back the copilot's tools |
| LLM | Claude API with tool use | Tool calling is the core of the copilot |
| Quality | pytest, ruff, GitHub Actions | Tests, evals and linting on every push |
| Optional later | Docker, AWS | Only if needed, and never blocks shipping |

## Risks
- **Spikes:** the forecast rarely predicts them, and they may drive a lot of battery revenue (assumption, M3 will test it)
- **Seasonality:** not yet tested on a summer with heatwaves, and v1 will go live in summer
- **Public accuracy:** a bad week is visible to everyone. Mitigated by showing the baseline next to the model, and by monitoring
- **Data sources:** depends on AEMO and Open-Meteo staying available and keeping their formats
- **Free-tier limits:** Streamlit apps sleep when idle and free databases have size limits
- **Copilot hallucination:** mitigated by tool-only numbers and the eval suite

## Open questions
- Should the optimiser account for forecast uncertainty, or use the point forecast only? **Answered for M3:** point forecast only, uncertainty deferred (decision 5).
- Is a separate spike-probability model worth building?
- Should the page show a forecast range (e.g. 10th to 90th percentile), not just one line?
