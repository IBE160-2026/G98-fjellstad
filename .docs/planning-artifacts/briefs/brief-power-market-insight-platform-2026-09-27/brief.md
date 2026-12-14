---
title: "Product Brief: Power Market Insight Platform"
status: draft
created: 2026-09-27
updated: 2026-12-14
---

# Product Brief: Power Market Insight Platform

## Executive Summary

A portfolio manager who hedges or trades power keeps asking the same question about many contracts at once: is the market pricing this contract above or below what the fundamentals suggest, by how much compared with the weather risk, and what does history say? Today the answer is spread across vendor platforms, spreadsheets and the analyst's own head.

The Power Market Insight Platform is a web application that will, over time, bring the tools for that work into one place. It is planned as six modules: (1) a short-term Nordic system price (SYS) forecast built top-down from realised bid curves, (2) a mid-term statistical model of forward price changes, (3) grid and availability with an AI assistant, (4) Products & Signals, (5) optimal portfolio management, and (6) a portfolio management simulator.

**This semester builds Module 4, Products & Signals.** It compares the market prices of financial power contracts (SYS, the Nordic price areas, Germany and the UK) with two references: a vendor fundamental price forecast (Volue) across its full weather outcome space, and the prices actually delivered in past years. The difference between the market price and the forecast mean is the signal. A market above the model is a sell signal; a market below it is a buy signal. Every signal is shown with its outcome space and ranked by its size relative to the weather risk.

Module 4 was chosen deliberately instead of the professor's recommended Module 1. Module 1 is the most experimental part of the platform: it is research-heavy, and only 45 days of bid curve data are available without a significant purchase. It would also take time away from the course's main goal, learning to build applications with AI. Module 4 has a clearer path to a finished, tested and runnable application, and the author can continue Module 1 research at work and after the course.

The project is built solo for IBE160 (Programming with AI, Høgskolen i Molde, autumn 2026), but to a professional bar: the author expects to use it at work. The ideas in this brief and its addendum are a starting point and are open to refinement throughout the project.

## The Problem

Comparing the forward market with a fundamental forecast sounds simple, but doing it properly across many contracts and markets is not:

- **The forecast comes in pieces.** Volue publishes several forecast models with different horizons, resolutions, scenario counts and issue schedules. Turning them into one consistent outcome space per contract has to be done the same way every time, and it is fiddly.
- **Contracts differ by market.** Calendar years, quarters, months, weeks, days and peak/off-peak segments, UK EFA periods and the UK peak definition, daylight-saving days with 23 or 25 hours, and prices in EUR or GBP all have to line up before market and model can be compared.
- **The mean hides the risk.** Comparisons often stop at the forecast mean. The weather outcome space and the historical record both matter when deciding whether a signal is worth acting on, but they are rarely shown next to it.
- **Signals move.** One snapshot is laborious enough; following how a signal develops over time for a contract or a spread, reproducibly and at any past date, is harder still.

Vendor platforms offer parts of this, but not in one place, not with the author's own conventions, and not in a form that can be extended with the author's own models.

The same pattern repeats across the rest of the platform. Explaining *why* the Nordic system price moved means manually combining bid curves, fundamentals and availability data. Commercial bottom-up forecasts do a reasonable job, but they are resource-heavy, complex and run externally, which limits how well a user can understand them and makes them impractical to re-run when new information arrives intraday. Forward price moves and area-level pricing under Flow-Based Market Coupling are just as hard to reason about without the right views. The cost of the status quo is slower, less rigorous and less repeatable analysis, with no fast way to check what the market is already pricing.

## The Solution

Module 4 is a web application. Its core user flow:

1. **Choose a market and a time.** Pick SYS, a Nordic price area, DE or UK, and an as-of time (default: now). The app uses the latest issue of each forecast model and the latest market close before that time, and shows exactly which ones it used.
2. **Read the signal overview.** Every tradable contract that is not yet in delivery is listed with its signal, its weather outcome space and its signal relative to the weather risk. A second overview places each contract both in the model's outcome space and in the historical record.
3. **Follow one contract through time.** Click a contract to see market against model with the outcome space, toggled between price levels (gross) and signal (net), next to the distribution of past delivered prices for a sample period the user chooses.
4. **Compare two contracts.** Add a second contract to see the spread, whether across time, across markets or both, with the same outcome space and history.
5. **Check the forward curve.** See the market's forward curve against the model, or for TTF gas, EUAs or API2 coal the market curve alone, and compare it with an earlier date.

**Key views** (detail in the addendum):

| View | What it shows |
|---|---|
| A. Signal overview | All tradable contracts for one market at the as-of time: signal, outcome space, signal relative to risk |
| B. Forward curve | Market against model with outcome space, compared with an earlier date |
| C. Contract over time | Market against model through time, gross or net, for future and already delivered contracts |
| D. Spreads | The same for the spread between two contracts |
| F. Click-through | From any contract in A straight to its history in C |
| G. Model against history | Each contract's market price as a percentile of the model outcome space and of past delivered prices |
| H. Historical outcomes | Distribution of past delivered prices for a contract or spread, for a chosen sample period |
| E. Arbitrage checker (bonus) | Quarters against their three months, and calendar years against their four quarters, using market prices only |

C, D and H share one interface, so the user can switch between gross and net, add a contract, show the spread and see the history without changing screens.

**Forecasts.** Three Volue forecast models are stitched together by priority: where they overlap, the one with the highest resolution and precision wins. The stitching must be consistent: every stitched series (prices now, and production later) uses the same forecast issues and the same scenario pairing, and the same inputs always give the same result. The model source sits behind its own interface, so the platform's own forecasts from Modules 1 and 2 can later replace or join Volue's.

**Data access.** The repository is public, and licensed data must never be in it. The app therefore reads data through one interface with three sources:

- **Live:** a user who has their own Volue key gets live data.
- **Demo:** approved users receive an expiring, revocable, read-only demo key that gives access to a stored database of real data the author fetched earlier. The author's own Volue key is never exposed, and demo use never triggers live calls with it. A pre-approved address (the professor's) gets a key straight away; other requests go to the author for approval.
- **Constructed:** a small, hand-built dataset in the repository powers the automated tests and lets the app start without any key, clearly labelled as constructed data.

## What Makes This Different

- **Three references in one place.** Market price, the model's full outcome space (not just its mean) and the delivered price history are shown together. View G makes this explicit by placing every contract on both a model scale and a historical scale.
- **Risk-aware and reproducible.** Signals are ranked relative to weather risk across all markets and contract types. Consistent stitching and full transparency about which data was used mean any result can be reproduced and checked later.
- **Owned and extendable.** The model source can be swapped out, so the same views can later show the platform's own forecasts, and the conventions (contract calendars, liquidity limits, UK specifics) are the author's own and can be edited.

No data advantage is claimed: any Volue subscriber can get the same inputs, and vendor platforms already do parts of this. The value is in combining them, in transparency, and in the domain judgement behind what is shown. Nor does the project claim that the signals are profitable. They are only as good as Volue's forecast, which this project does not verify. Until a forecast's skill has been tested against realised outcomes, a gap between market and model is a prompt to investigate, not a reason to trade.

The platform's longer-term methodological bet remains Module 1: building the short-term forecast top-down from a realised historical bid curve, adjusted for what has changed since, rather than rebuilding supply and demand bottom-up. Module 4 is built so that such a forecast can plug straight into its views once it exists.

## Who This Serves

**Primary users:** the author and professional colleagues in Nordic power trading and hedging, who need a fast, transparent view of where the market stands against fundamentals and history, to inform real decisions.

**Secondary audience:** this is also a graded IBE160 deliverable at Høgskolen i Molde, with hand-in in December 2026 (the final date is being confirmed with the professor). The professor reviews this brief and its revisions, and the examiner must be able to run the application from the README using demo access.

## Success Criteria

**Functionality**
- The core flow (steps 1–5) and views A–D and F–H work end to end in demo mode for every market in scope: SYS, the Nordic price areas, DE and UK.
- For any as-of time, the app shows which forecast issue of each model and which market close it used, and these are the latest available before that time.
- The signal overview shows only contracts that are not yet in delivery and that fall within the user's liquidity limits, and the user can edit those limits.

**Correctness**
- Automated tests built on small, constructed cases with hand-calculated answers cover the calculation logic: as-of selection, contract periods and peak/off-peak hours (including 23- and 25-hour days and UK EFA calendars), averaging forecasts over a delivery period, stitching, currency conversion, signals and signal relative to risk, spreads, and historical percentiles.
- Stitching is reproducible: the same inputs and settings give the same outcome space, and all stitched series use the same forecast issues and scenario pairing.
- The author cross-checks a sample of contracts, markets and dates against independent calculations and records which checks were made and what they showed.

**Runnability and security**
- Someone with a fresh clone can follow the README to start the app, and with a demo key can see the stored real data.
- The author's Volue key and licensed data never appear in the repository, and demo use never triggers live calls with the author's key. Demo keys expire and can be revoked.
- The automated tests run with one command, and in continuous integration on every push.

**Process**
- Requirements can be traced from this brief through PRD, architecture and stories to code, and the AI-assisted work is documented in session logs and decision logs.

## Scope

**In for this semester: all of Module 4.**
- Views A–D and F–H, for SYS, the Nordic price areas, DE and UK, across calendar years, quarters, months, weeks, days and peak/off-peak, including UK EFA periods.
- Forecast stitching across the three Volue models, as-of selection, currency conversion, and daylight-saving handling.
- Historical delivered prices for views G and H, with a user-chosen sample period.
- The data layer with live, demo and constructed sources, and demo access control.

Module 4 is delivered in stages, each leaving the app runnable. The order follows technical dependencies and is set in architecture and epics. The first stage is a thin end-to-end slice (one market, as-of selection, signal overview and one contract over time, running in demo mode), which later stages extend view by view.

**Bonus if time allows:** E, the arbitrage checker. It is also a useful indicator of how liquid contracts are.

**Out of scope for this semester:**
- Modules 1, 2, 3, 5 and 6 (see Vision; detail in the addendum).
- Adjusting forecasts that are out of date with Module 2 sensitivities (a later hook in Module 4).
- The platform's own forecasts, and verifying the skill of Volue's forecast.
- Adjusting historical prices for differences between market regimes; the user controls history only through the sample period.
- Live intraday market prices; the app works from closing prices, with open, high and low available.
- A previously considered news synthesizer has been dropped entirely.

**Not yet decided:**
- Tech stack: chosen in architecture as the simplest stack that works, and justified. The professor's reference architecture (`technology.md`) is a starting point, not a requirement. Python remains a strong fit for the calculations.
- Stitching method: random resampling of scenario paths is the leading candidate, with alternatives open. The consistency requirement is fixed.
- How demo access is built (hosting of the stored database, key issuing, email flow): decided in architecture.
- Exact Volue series names, and whether UK closes, FX rates and TTF, EUA and API2 prices are available through Volue: confirmed during the PRD.
- Visual design: decided in the UX phase.

## Vision

Over time the platform grows into a complete working tool for a portfolio manager who hedges or trades power. The current, tentative order after Module 4 is 5, 2, 6, 3, 1, and it may change.

- **Module 5, optimal portfolio management**, builds proprietary or hedging portfolios on Module 4's signals and outcome space, including optimal hedge ratios.
- **Module 2, mid-term statistical model**, explains forward price changes from fundamentals and can adjust out-of-date forecasts in Modules 4 and 5.
- **Module 6, portfolio management simulator**, lets users run virtual portfolios against mandates in real time, without money and without trading in hindsight.
- **Module 3, grid and availability**, maps transmission and production availability over time, with an AI assistant for grid bottlenecks and Flow-Based Market Coupling.
- **Module 1, short-term SYS forecast**, tests the top-down bid curve method and, if it proves itself, plugs into Module 4 as another model source.

Module 4's foundations carry through all of them: the as-of discipline (in Module 6 it becomes the rule against trading in hindsight), consistent stitching, access control, and a model source that can be swapped. In the longest term, the platform's reach extends from the Nordic system price to area-level pricing across the Nordics, CWE and the Baltics.
