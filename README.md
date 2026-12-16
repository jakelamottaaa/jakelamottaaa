# Hi there 👋

I build data-heavy Python systems for real-time markets: streaming market data, signal engines, backtesting and the ops tooling that keeps them running 24/5 on my own hardware.

Most of my work lives in private repositories. This page summarises what they do and how they're built, **without code, credentials, strategy parameters or results**. Happy to walk through them in an interview.

---

## 📈 Momentum — real-time stock leaderboard and trading platform
`Python` · `asyncio` · `SQLite` · `JavaScript` · `systemd` · `GitHub Actions` · private · ~2,900 commits · 1,000+ PRs · started 2023 · in production since Sep 2026

A production system running on a self-hosted Linux server that ranks the fastest-moving US stocks across pre-market, regular and after-hours sessions.

- **Live market data**: native broker API bridge streaming quotes and 1-minute candles, with freshness checks, source fallback and automatic reconnection.
- **Rankings**: four live Top-10 boards with shared candle and statistics pipelines; stale data is masked, never shown as current.
- **Signals and alerts**: trend-signal engine on live candles, deduplicated, durable outbox delivering alerts to Telegram.
- **Automated execution**: risk-gated order engine with position sizing, protective stops, daily-loss limits and reconciliation against the broker as the ledger.
- **Research lab**: nightly replay/backtest harness with walk-forward validation, control groups and significance checks before any setting can go live.
- **Dashboard**: responsive web dashboard plus a small Android wrapper app.
- **Engineering practice**: 270+ Python modules, 160+ test files, every change via PR with a mandatory CI gate on a self-hosted runner, release controller with health/resource observation and rollback, memory-capped research jobs.

### System architecture

```mermaid
flowchart TD
    subgraph SRC["Market data sources"]
        B[("Broker API<br/>quotes + 1-min candles")]
        TV[("Screener API<br/>fallback")]
    end

    subgraph HOST["Self-hosted Linux server"]
        BR["Market-data bridge<br/>single authenticated owner"]
        RK["Ranking engine<br/>4 live Top-10 boards"]
        SG["Signal engine<br/>trend detection on live candles"]
        EX["Execution engine<br/>risk gates · sizing · stops"]
        OB[("Durable outbox<br/>SQLite, deduplicated")]
        LAB["Research lab<br/>nightly replays"]
        DB[("Candle and<br/>session archive")]
    end

    subgraph OUT["Outputs"]
        UI["Web dashboard<br/>+ Android app"]
        TG["Telegram alerts"]
        BK["Broker orders"]
    end

    B --> BR
    TV -. "only when primary is down" .-> RK
    BR --> RK --> UI
    BR --> DB --> LAB
    RK --> SG --> OB --> TG
    SG --> EX --> BK
    BK -. "reconcile: broker is the ledger" .-> EX
    LAB -. "settings only after walk-forward gate" .-> EX
```

### From signal to order

```mermaid
sequenceDiagram
    autonumber
    participant D as Market-data bridge
    participant S as Signal engine
    participant O as Alert outbox
    participant E as Execution engine
    participant B as Broker

    D->>S: closed 1-min candle
    S->>S: evaluate trend signal on board stocks
    S->>O: BUY event (idempotent key)
    O-->>O: retry until delivered (Telegram)
    S->>E: verified signal
    E->>B: fetch positions and orders
    B-->>E: fresh account replay
    alt all risk gates pass
        E->>B: limit entry + protective stop
        B-->>E: fill / stop acknowledged
    else stale data, exposure or loss limit
        E-->>E: skip entry, log reason
    end
```

### Research lab: how a setting earns its way to production

```mermaid
flowchart TD
    I["Idea or hypothesis"] --> R["Replay on recorded sessions<br/>(both candle orderings)"]
    R --> C{"Beats live baseline<br/>and random control?"}
    C -- no --> X["Rejected and documented"]
    C -- yes --> W{"Walk-forward gate<br/>on unseen sessions"}
    W -- fail --> X
    W -- pass --> F["Frozen challenger<br/>forward-tested on new sessions"]
    F --> K{"Still ahead?"}
    K -- no --> X
    K -- yes --> P["Applied live, within<br/>owner-approved bounds"]
```

### Trading-day coverage (US Eastern)

```mermaid
gantt
    title Sessions tracked each trading day
    dateFormat HH:mm
    axisFormat %H:%M
    section Sessions
    Pre-market          :pre, 04:00, 09:30
    Regular hours       :rth, 09:30, 16:00
    After-hours         :post, 16:00, 20:00
    section Background
    Nightly research and backfill :crit, 20:00, 23:59
```

### Development activity

```mermaid
%%{init: {'theme':'base','themeVariables':{'xyChart':{'plotColorPalette':'#2f81f7, #f78166'}}}}%%
xychart-beta
    title "Commits per month"
    x-axis ["Sep 2026", "Oct 2026", "Nov 2026", "Dec 2026*"]
    y-axis "Commits" 0 --> 1200
    bar [942, 558, 1141, 300]
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'xyChart':{'plotColorPalette':'#2f81f7, #f78166'}}}}%%
xychart-beta
    title "Merged pull requests per month"
    x-axis ["Sep 2026", "Oct 2026", "Nov 2026", "Dec 2026*"]
    y-axis "Merged PRs" 0 --> 600
    bar [165, 157, 539, 141]
    line [165, 157, 539, 141]
```
<sub>* December to the 16th.</sub>

```mermaid
pie showData
    title Codebase by language (bytes)
    "Python" : 4141632
    "HTML" : 374023
    "JavaScript" : 44462
    "Shell" : 18677
    "Java + TypeScript" : 10356
```

## 🧩 Pinegenerator — strategy builder and PineScript generator
`React 19` · `Tailwind` · `FastAPI` · `MongoDB` · `Docker` · `Stripe` · private · since Jan 2026

Web app that takes a trading idea from indicator selection through backtesting to TradingView-ready PineScript.

- Strategy builder with 25+ classic, momentum, mean-reversion and market-structure strategies.
- Backtesting engine reporting return, drawdown, win rate, Sharpe ratio and equity curve.
- AI assistant for strategy ideas; accounts, plan limits and subscriptions.
- 🌐 Live: https://pinegenerator-frontend.onrender.com

## 🔍 Pine Screener Research — dependency-free Python screener
`Python 3.11` · `TOML` · `pytest` · private · Oct 2026

Command-line screener that scans watchlists on confirmed 1-minute candles with configurable indicators (SMA, EMA, RSI, ATR, ROC and more), crossover/comparison filters, freshness and history checks, and JSON/table output with config hashes for reproducible, auditable scans.

---

## Public work
- [career-ops](https://github.com/jakelamottaaa/career-ops) — fork of an AI job-search agent
- [TradingView-API](https://github.com/jakelamottaaa/TradingView-API) — fork of a TradingView real-time data client

## Toolbox
**Languages:** Python, JavaScript/TypeScript, SQL, Bash · **Backend:** FastAPI, asyncio, SQLite, MongoDB · **Frontend:** React, Tailwind, HTML/CSS · **Ops:** Linux, systemd, Docker, GitHub Actions, self-hosted CI · **AI:** LLM-assisted development and agent workflows
