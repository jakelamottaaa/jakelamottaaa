<a href="https://jakelamottaaa.github.io/jakelamottaaa/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Real-time market systems, built to keep running. Open the live page." src="assets/banner-light.svg" width="100%">
</picture>
</a>

I build Python platforms that stream live prices, rank stocks, test ideas and place guarded orders, on a server I run myself.

**[See the live page](https://jakelamottaaa.github.io/jakelamottaaa/)** for a moving demo, charts and the design decisions behind the work. My main repositories are private, so there is no code, account data or trading result here. I am happy to walk through them in an interview: [find me on LinkedIn](https://www.linkedin.com/in/jlcabilin).

## Momentum: live stock rankings and trading

Four Top 10 boards rank the fastest-moving US stocks before, during and after market hours. The same data drives alerts, automated orders and a nightly research lab.

**3,176** commits · **1,105** merged pull requests · **1,990** automated tests · started 2023, in production since September 2026

<img alt="Momentum dashboard with four ranked boards showing price, change, volume and quote age" src="assets/dashboard-desktop.png" width="100%">

<sub>Test data. Tickers and numbers are fictional.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Broker data flows through a market-data bridge into ranking, signal and execution engines, with alerts to Telegram and a nightly research lab" src="assets/architecture-light.svg" width="100%">
</picture>

- **Old prices are hidden.** Stale quotes are masked on the boards and refused by the order code.
- **The broker is the ledger.** Positions are reconciled with the broker before a new entry.
- **Ideas must beat chance.** Replays run against a control group, then on unseen sessions, then forward in time.
- **Releases prove themselves.** Every change passes the full test run, and each deploy is watched and can roll back.

`Python` `asyncio` `SQLite` `JavaScript` `systemd` `GitHub Actions`

## Pinegenerator: from trading idea to script

A web app that goes from picking indicators, through a backtest, to a script that runs on TradingView. More than 25 built-in strategies, accounts and paid plans. [Open the live site](https://pinegenerator-frontend.onrender.com).

`React` `Tailwind` `FastAPI` `MongoDB` `Docker` `Stripe`

## Pine Screener Research: repeatable stock scans

A command-line screener with no runtime dependencies. Each result records its settings and input data as hashes, so a scan can be repeated and checked.

`Python` `TOML` `pytest`

<sub>Counts as of 24 December 2026. I work with AI coding agents; nothing merges until the tests pass.</sub>
