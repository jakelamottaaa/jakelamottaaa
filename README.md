# Hi there 👋

I build data-heavy Python systems for real-time markets: streaming market data, signal engines, backtesting and the ops tooling that keeps them running 24/5 on my own hardware.

Most of my work lives in private repositories. This page summarises what they do and how they're built, **without code, credentials, strategy parameters or results**. Happy to walk through them in an interview.

---

## 📈 Momentum — real-time stock leaderboard and trading platform
`Python` · `asyncio` · `SQLite` · `JavaScript` · `systemd` · `GitHub Actions` · private · ~2,900 commits · 1,000+ PRs · started 2023 · in production since Sep 2026

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="2,900+ commits, 1,000+ merged pull requests, 276 Python modules, 163 test files" src="assets/stats-light.svg" width="100%">
</picture>

A production system running on a self-hosted Linux server that ranks the fastest-moving US stocks across pre-market, regular and after-hours sessions.

- **Live market data**: native broker API bridge streaming quotes and 1-minute candles, with freshness checks, source fallback and automatic reconnection.
- **Rankings**: four live Top-10 boards with shared candle and statistics pipelines; stale data is masked, never shown as current.
- **Signals and alerts**: trend-signal engine on live candles, deduplicated, durable outbox delivering alerts to Telegram.
- **Automated execution**: risk-gated order engine with position sizing, protective stops, daily-loss limits and reconciliation against the broker as the ledger.
- **Research lab**: nightly replay/backtest harness with walk-forward validation, control groups and significance checks before any setting can go live.
- **Dashboard**: responsive web dashboard plus a small Android wrapper app.
- **Engineering practice**: 270+ Python modules, 160+ test files, every change via PR with a mandatory CI gate on a self-hosted runner, release controller with health/resource observation and rollback, memory-capped research jobs.

### Screenshots

<sub>Rendered from test data: tickers and numbers are fictional.</sub>

<img alt="Momentum dashboard: four live Top-10 boards with price, change, volume, relative volume and quote age" src="assets/dashboard-desktop.png" width="100%">

<table><tr>
<td width="72%"><img alt="Research lab: session coverage, evidence catalog and session inspector" src="assets/zenith-laboratory.png" width="100%"></td>
<td width="28%"><img alt="Mobile dashboard" src="assets/dashboard-mobile.png" width="100%"></td>
</tr><tr>
<td align="center"><sub>Research lab</sub></td><td align="center"><sub>Mobile</sub></td>
</tr></table>

### System architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Architecture: broker data flows through a market-data bridge into ranking, signal and execution engines, with alerts to Telegram and a nightly research lab" src="assets/architecture-light.svg" width="100%">
</picture>

### From signal to order

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signal-flow-dark.svg">
  <img alt="Five steps from a closed candle to a protected order, with risk gates that skip the order on failure" src="assets/signal-flow-light.svg" width="100%">
</picture>

### Research lab: how a setting earns its way to production

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/research-gate-dark.svg">
  <img alt="Six stages from idea to live; failing any gate rejects the idea" src="assets/research-gate-light.svg" width="100%">
</picture>

### Trading-day coverage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sessions-dark.svg">
  <img alt="Pre-market 04:00-09:30, regular 09:30-16:00, after-hours 16:00-20:00 ET, research overnight" src="assets/sessions-light.svg" width="100%">
</picture>

### Development activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg">
  <img alt="Commits per month: Sep 942, Oct 558, Nov 1,141, Dec 300. Merged PRs: 165, 157, 539, 141" src="assets/activity-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
  <img alt="Codebase by language: Python 90.3%, HTML 8.2%, other 1.5%" src="assets/languages-light.svg" width="100%">
</picture>

## 🧩 Pinegenerator — strategy builder and PineScript generator
`React 19` · `Tailwind` · `FastAPI` · `MongoDB` · `Docker` · `Stripe` · private · since Jan 2026

Web app that takes a trading idea from indicator selection through backtesting to TradingView-ready PineScript.

<img alt="Pinegenerator landing page" src="assets/pinegenerator-home.png" width="100%">

- Strategy builder with 25+ classic, momentum, mean-reversion and market-structure strategies.
- Backtesting engine reporting return, drawdown, win rate, Sharpe ratio and equity curve.
- AI assistant for strategy ideas; accounts, plan limits and subscriptions.
- 🌐 Live: https://pinegenerator-frontend.onrender.com

## 🔍 Pine Screener Research — dependency-free Python screener
`Python 3.11` · `TOML` · `pytest` · private · Oct 2026

Command-line screener that scans watchlists on confirmed 1-minute candles with configurable indicators (SMA, EMA, RSI, ATR, ROC and more), crossover/comparison filters, freshness and history checks, and JSON/table output with config hashes for reproducible, auditable scans.

<img alt="Screener demo output: one symbol matched, one filtered, one with no data" src="assets/pine-screener-demo.svg" width="100%">

---

## Public work
- [career-ops](https://github.com/jakelamottaaa/career-ops) — fork of an AI job-search agent
- [TradingView-API](https://github.com/jakelamottaaa/TradingView-API) — fork of a TradingView real-time data client

## Toolbox
**Languages:** Python, JavaScript/TypeScript, SQL, Bash · **Backend:** FastAPI, asyncio, SQLite, MongoDB · **Frontend:** React, Tailwind, HTML/CSS · **Ops:** Linux, systemd, Docker, GitHub Actions, self-hosted CI · **AI:** LLM-assisted development and agent workflows
