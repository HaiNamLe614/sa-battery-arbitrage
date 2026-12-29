# Decisions

Decisions already made, why, and what they cost. Add new ones at the bottom. If a change would contradict one of these, discuss it first.

## 1. Locked test period: 1 Aug to 31 Oct 2025 (M1, 2026-11-04)
**Decision:** Train 17 Feb 2024 to 30 Apr 2025, validate May to Jul 2025, test 1 Aug to 31 Oct 2025. Intervals are assigned to the trading day by their start time. The test period is used only for final scoring, never for tuning or design choices.

**Why:** A chronological split matches how the model is used: it always forecasts a future it hasn't seen. The latest three months give the most honest estimate of live accuracy.

**Trade-off:** These three months can't be used for training, and they cover only one season (spring), so the test score says nothing about summer heatwaves.

**Caveat (recorded honestly):** M0's exploration ran on Aug to Oct 2025 before the split existed. M1's baseline choice and the 1–7 Oct error analysis also used test data. No model settings were tuned on test, but feature ideas were partly informed by it. From M3 on, all design choices use train and validation only.

## 2. Day-ahead weather forecasts, not actual weather (M2, 2026-11-06)
**Decision:** Weather features use Open-Meteo's Previous Runs API, `*_previous_day1` (the value predicted 24 h before valid time), for Adelaide, Snowtown and Hallett. The model uses all four variables (temperature, 100 m wind, solar, cloud) from all three locations. Adelaide was chosen mainly for demand and rooftop solar, Snowtown and Hallett for wind farms.

**Why:** At midnight you only have forecasts. Training on actual weather would leak information and overstate accuracy.

**Trade-off:** The archive starts in Feb 2024, which limits history. Forecast error adds noise. For the last hours of the day, `previous_day1` may come from a run published slightly after midnight, so this is a close approximation, not an exact replay.

## 3. L1 (MAE) objective (M2, 2026-11-06)
**Decision:** LightGBM is trained with `objective="l1"` and early stopping on validation MAE. MAE is the headline metric, reported overall, for normal intervals and for spikes (above 300 AUD/MWh).

**Why:** SA prices have extreme spikes (up to 14,500 AUD/MWh). Squared error would let a handful of intervals dominate training. L1 matches the evaluation metric and predicts the typical price. We assume typical prices drive most of the revenue, which M3 will test.

**Trade-off:** The model predicts a median, so it almost never forecasts spikes. On validation, spikes were about 60% of the remaining error. Spikes may need a separate probability model later.

## 4. Data starts on 17 Feb 2024 (M2, 2026-11-06)
**Decision:** All modelling data starts on 17 Feb 2024, although prices are available from Nov 2023.

**Why:** It's the first full day where every weather feature exists. Wind at 100 m starts on 16 Feb 2024 at 16:00, and temperature, solar and cloud on 19 Jan 2024. This keeps one consistent feature set with no imputation.

**Trade-off:** It drops about 3.5 months of price history, which leaves only about 14 months for training, a single summer.

## 5. Optimiser uses the point forecast only (M3, 2026-12-29)
**Decision:** The optimiser plans with the single LightGBM price per interval. Forecast uncertainty is deferred.

**Why:** It's the simplest version that can be tested end to end, and it gives a revenue number that any uncertainty method would have to beat.

**Trade-off:** The forecast is a median and rarely predicts spikes, so the plan won't hold energy back for a possible spike. The gap to perfect foresight shows the most that better forecasts or uncertainty handling could add.

## 6. Battery modelling conventions (M3, 2026-12-29)
**Decision:** Losses are split evenly (square root of 0.9 each way). Power is measured at the grid connection. One cycle is 2 MWh leaving storage. Each day starts and ends empty, or at the reserve level if one is set. The simple rule spreads its energy evenly across both windows. The model stays a pure LP, with a check that it never charges and discharges at once.

**Why:** Even losses are a common convention. Independent days are easy to compare, and stop the plan using energy it never bought. An even spread doesn't depend on lucky timing.

**Trade-off:** The battery can't save cheap late-night energy for the next morning, so revenue is probably a little understated. Wear costs are ignored, so it will cycle for very small gains.
