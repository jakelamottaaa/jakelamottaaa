<a href="https://jakelamottaaa.github.io/jakelamottaaa/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Real-time market systems, built to keep running. Open the live page." src="assets/banner-light.svg" width="100%">
</picture>
</a>

I build Python platforms that stream live prices, rank stocks, test ideas and place guarded orders, on a server I run myself. I have been an AI practitioner for more than three years.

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

## More than three years of working with AI

I am an AI practitioner: I use AI to build and run real systems, inside limits I set. My way of working went from AI-assisted coding to directing several agents.

- **2023: start with a real problem.** I began Momentum and Pinegenerator with AI-assisted Python, to turn my own trading questions into working tools.
- **January 2026: let an agent build an app.** An AI app builder produced a full version of Pinegenerator, from the web page to the database. In December I replaced it with a smaller one that has no dependencies.
- **September 2026: make agents work through pull requests.** Momentum went into production. OpenAI Codex proposed changes on branches, and automated tests decided what could merge.
- **October 2026: write the rules down.** I gave the agents a rulebook for safety, testing and releases, and added Claude Code as my main coding agent.
- **November 2026: build a team of agents.** I wrote my own skills, brought in Codex and Google Antigravity for second opinions, and set up an agent that audits the research lab on a schedule.
- **Today: direct, check, decide.** Agents write most of the code. I set the goal, demand evidence and make the decisions that involve money or risk.

## AI skills I wrote for my coding agents

A skill is a written procedure that a coding agent loads when a task needs it. I wrote 13 skills and one review agent for Claude Code. They hold the rules I would otherwise repeat in every session.

**Release and check production**

- `ship`: takes named pull requests from merge to release. It finds related ones, waits for the tests, runs the release tool, checks the result live and records it.
- `live-check`: gives one read-only verdict on production: version, price age, newest candle, order engine and login budget.
- `momentum-production-delivery`: traces a fault from the data feed to the screen, fixes the cause and proves the fix on live data.

**Test trading ideas honestly**

- `replay-study`: sets the rules for a backtest: post the plan first, compare with the live settings, test neighbouring values and say how many variants were tried.
- `replay-skeptic`: a review agent that may not change anything. It tries to break a study's conclusion before I see a proposal.
- `momentum-typesafe`: lets AI judge the meaning of news and filings, and keeps prices, risk limits and orders in ordinary code.

**Put other AI models to work**

- `codex`: hands one scoped task to OpenAI Codex in a separate copy of the code. Its answer is untrusted until the changes are read and the tests run again.
- `agy`: does the same with Google Antigravity, through a wrapper that refuses production folders, credentials and unsafe modes.
- `agy-council`: asks Claude and two other model runs the same question separately, then compares where they disagree.
- `agy-plan`, `agy-boost`, `agy-goal`, `agy-teamwork`, `agy-browser`: shortcuts for a second plan, hard bugs, long runs, team runs and web pages, all behind the same wrapper.

I also use skills and plugins by others: [Superpowers](https://github.com/obra/superpowers) (debugging, test-first work, plans and final checks), [grill-me](https://github.com/mattpocock/skills) (questions that test a plan), [TypeSafe](https://docs.typesafe.ai) (typed AI judgments), [Ponytail](https://github.com/DietrichGebert/ponytail) (smaller changes), [Caveman](https://github.com/JuliusBrussee/caveman) (shorter replies).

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
