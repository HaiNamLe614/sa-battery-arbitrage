# CLAUDE.md

## Project
SA Tomorrow: a public page that forecasts tomorrow's SA1 electricity prices, plans a battery's charge/discharge schedule, shows yesterday's forecast vs actual prices, and later adds an AI copilot.
Primary user: a battery operations analyst at a small SA battery owner. Secondary: the public.

Read these before planning anything:
- docs/PRD.md: scope, milestones, success metrics and tech stack
- README.md: results so far
- docs/decisions.md: decisions already made and why
- docs/plans/<milestone>.md: the agreed plan for the current milestone, if it exists, and which step I'm on
- docs/data.md: data files, columns, units and traps
- docs/dev-log.md: what happened in recent sessions

## How I want to work
- I'm learning this stack. Explain what you're about to do and why before making changes.
- Explain new ideas in plain English with a small worked example first, then the details.
- Keep changes small. One milestone step at a time, following the plan in docs/plans/.
- Don't write the core logic of a milestone (features, optimiser, copilot tools and prompts) unless I ask. Help me write it, review it and test it.
- After any change, tell me how to verify it.
- If a change would contradict docs/PRD.md or docs/decisions.md, stop and tell me instead of doing it.
- Before ending a session, remind me to add 2 to 3 lines to docs/dev-log.md.

## Commands and layout
- Run Python with `uv run`, add packages with `uv add`
- Notebooks in notebooks/, scripts in scripts/, package code in src/, tests in tests/
- Data lives in data/ and is never committed
- Secrets (API keys, database URL) live in .env locally and in GitHub Actions secrets, never in code or commits

## Stack rules
- Keep everything on free tiers: GitHub Actions for scheduling, Neon or Supabase Postgres, Streamlit Community Cloud
- Don't add a paid service, a new framework or Docker/AWS without asking me first

## Rules that must not be broken
- No leakage: every feature must be known at midnight before the trading day being forecast
- Weather features use day-ahead forecasts ("previous day 1"), never actual weather
- Timestamps are AEMO market time (UTC+10, no daylight saving) and mark the END of each 5-minute interval
- Train: 17 Feb 2024 to 30 Apr 2025. Validation: May to Jul 2025. Test: 1 Aug to 31 Oct 2025
- The test period is locked. Never tune or make decisions based on it
- Battery: 1 MW, 2 MWh, 90% round-trip efficiency, at most one full cycle per day
- Backtests plan with the forecast but earn revenue at actual prices
- Monitoring scores a forecast only after that day's actual prices are published
- A retrained model only replaces the live one if its validation MAE is lower, and every retrain is logged in MLflow
- The copilot must only state numbers that come from a tool result
- The public page always shows the real track record, and credits AEMO and Open-Meteo
- Don't use $ signs in notebook markdown, write AUD/MWh instead
