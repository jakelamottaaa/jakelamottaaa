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

**3,196** commits · **1,114** merged pull requests · **1,994** automated tests · started 2023, in production since September 2026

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

## Pinegenerator: does a strategy survive its costs?

Pick one of 12 strategies, see the result after fees, check whether it was a lucky setting, and test it on later prices. Then copy the same rules as a TradingView script. **[Test a strategy](https://pinegenerator-frontend.onrender.com)**, no account needed.

`JavaScript` `no dependencies` `European Central Bank data`

## Deskfolio Trainer: practise on real market history

Choose up, out or down on a hidden stretch of history, move forward in time, then compare yourself with simply holding. It installs on a phone and works offline. **[Play a round](https://jakelamottaaa.github.io/deskfolio-trainer/)** or [read the code](https://github.com/jakelamottaaa/deskfolio-trainer).

`JavaScript` `installable web app` `offline`

## Pine Screener Research: repeatable stock scans

A command-line screener with no runtime dependencies. Each result records its settings and input data as hashes, so a scan can be repeated and checked.

`Python` `TOML` `pytest`

<sub>Counts as of 24 December 2026. I work with AI coding agents; nothing merges until the tests pass.</sub>
