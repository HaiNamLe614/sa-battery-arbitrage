# CLAUDE.md

## Project
Day-ahead price forecasting, battery scheduling and an LLM analyst copilot for the SA1 electricity market.
User: a battery operations analyst at a small SA battery owner.
Read docs/PRD.md for scope, milestones and tech stack, and README.md for results so far.

## How I want to work
- I'm learning this stack. Explain what you're about to do and why before making changes.
- Keep changes small. One milestone step at a time.
- Don't write the core logic of a milestone (features, optimiser, copilot tools and prompts) unless I ask. Help me write it, review it and test it.
- After any change, tell me how to verify it.
- Before ending a session, remind me to add 2 to 3 lines to docs/dev-log.md.

## Commands
- Run Python with `uv run`, add packages with `uv add`
- Notebooks live in notebooks/, scripts in scripts/, package code in src/
- Data lives in data/ and is never committed
- API keys live in .env, which is never committed

## Rules that must not be broken
- No leakage: every feature must be known at midnight before the trading day being forecast
- Weather features use day-ahead forecasts ("previous day 1"), never actual weather
- Timestamps are AEMO market time (UTC+10, no daylight saving) and mark the END of each 5-minute interval
- Train: 17 Feb 2024 to 30 Apr 2025. Validation: May to Jul 2025. Test: 1 Aug to 31 Oct 2025
- The test period is locked. Never tune or make decisions based on it
- The copilot must only state numbers that come from a tool result
- A retrained model only replaces the live one if its validation MAE is lower, and every retrain is logged in MLflow
- Monitoring compares each forecast with actual prices only after those prices are published, never before
- Don't use $ signs in notebook markdown, write AUD/MWh instead
