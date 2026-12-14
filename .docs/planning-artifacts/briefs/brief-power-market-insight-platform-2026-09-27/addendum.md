---
title: "Addendum: Power Market Insight Platform"
status: draft
created: 2026-09-27
updated: 2026-12-14
---

# Addendum: Power Market Insight Platform

Supporting detail for downstream PRD and architecture work, not brief content itself. Sources:
- the author's idea notes, `docs/app-idea/draft-ibe160-app-idea.md` (updated 2026-12-14)
- the professor's feedback on the first brief (`tilbakemelding-product-brief.md`, next to this file)
- the assessment guide (`docs/course/sensorveiledning-ibe160-del1.md`)
- the professor's reference architecture (`.docs/planning-artifacts/architecture/technology.md`)
- the decision log (`.memlog.md`)

The author's notes are rough first thoughts and are polished here. They are open to refinement, and the author explicitly invites critical research and better suggestions, especially on methodology and portfolio theory.

The screenshots referred to in the idea notes are private work material. They are kept only on the author's machine (`docs/private/`, gitignored) and must never be committed. The examples are illustrations, not designs: the implementation may look different as long as it meets the functional needs.

## Module 4: Products & Signals (this semester's build)

### Signal definition

- **Signal** = market price − forecast mean, for the same market and delivery period. Market above the model is a sell signal; market below it is a buy signal.
- **Outcome space:** the distribution of the forecast's weather scenarios for the delivery period, shown as percentiles or similar. There are several reasonable ways to show it; the author's examples show more than one.
- **Signal relative to risk** = signal ÷ standard deviation of the weather outcome space. It ranks contracts in a simple risk/reward way based on weather risk.

### Markets and contracts

- **Power markets:** SYS, the Nordic price areas (EPADs), DE and UK. The forward curve view (B) also covers TTF gas, EUAs and API2 coal, with market prices only, since there is no forecast for these.
- **Contract types:**
  - calendar years, quarters, months, weeks and days
  - peak and off-peak segments; for DE these are believed to go down to single days (to be confirmed)
  - for UK: EFA months, quarters and seasons, and the UK peak definition
- **Delivery status:**
  - Views A, B and G use only contracts that are not yet in delivery.
  - Views C, D and H also allow contracts that have already delivered.
- **Liquidity limits:** these define which contracts count as practically tradable. They are editable by the user and may differ by market. Defaults:
  - months up to 6 months ahead
  - quarters up to 3 years ahead
  - calendar years up to 5 years ahead
- **Calendar details:** daylight-saving days have 23 or 25 hours. Peak hours differ by market.
- **Cross-market differences:** spreads between markets with different calendars or peak definitions (for example UK against a Nordic area) are handled pragmatically. The PRD decides the exact rule.

### Forecast input and as-of logic

Volue price forecasts, by priority. Figures are approximate, from the author's recollection, and are confirmed during the PRD.

| Model | Horizon | Scenarios | Resolution | Issued | Example series |
|---|---|---|---|---|---|
| EC00/EC12 ensemble | ~15 days | ~50 | 15 min | ~hourly | `pri no2 spot ec00ens €/mwh cet min15 f` |
| EC monthly | ~46 days | ~100 | 15 min | daily | `pri no2 spot ecmonthly €/mwh cet min15 f` |
| Long-term weather years | to the end of the 5th calendar year, counting the current one | ~30 | hourly | ~every 2 weeks, on different days for Nordic and continental areas | `pri no2 fwd weather30 €/mwh cet h f` |

- Where models overlap, the one with the highest resolution and precision wins.
- For a given as-of time, the app uses the latest issue of each model published before that time. It shows the user which issues were used.
- Forecasts are generally in EUR, including for UK.
- A standard naming convention across areas is expected to keep the cost of adding markets low.

### Stitching the outcome space

The three models have different scenario sets, so a scenario in one model has no natural partner in the next, and meteorological consistency across the stitch point isn't really achievable.

- **Leading candidate:** random resampling, which pairs scenario paths at random and gives up persistence across the stitch point. The author believes this is common practice and will check how colleagues do it.
- **Alternatives that stay open:** rank pairing, or combining percentiles weighted by hours.
- **Hard requirement:** stitching is consistent across all series stitched together (prices now; production and other series later). They use the same forecast issues and the same scenario pairing.
- **Reproducibility:** the same inputs and settings give the same result, for example by using a fixed random seed.

### Market prices

- Prices come from the Volue API; using them here raises no redistribution problem.
- The closing price is the default. Open, high and low are also available, and the app shows which one is used and when it is from.
- UK closes are believed to be available only in GBP, so they are converted to EUR. The source and time of the exchange rate are stated.

### Views

- **A. Signal overview:** choose a market and an as-of time (default: as recent as possible). For all tradable contracts not yet in delivery, show the signal, the outcome space and the signal relative to risk. The screen states which forecast issues and which market prices were used.
- **B. Forward curve:** for a power market or commodity, the market forward curve against the model, with the outcome space and matching periods. Compare it with an earlier date. Commodities without a forecast show the market curve only.
- **C. Contract over time:** follow one contract through time, showing market against model with outcome-space percentiles.
  - Works for contracts not yet delivered and for delivered ones, where the delivered price is also shown.
  - Toggles between gross price levels and net signal (market against the model mean as baseline, with the outcome space around it). The net view makes timing easier to judge.
- **D. Spreads:** the same as C for the difference between two contracts:
  - time spreads (same market, different periods)
  - geographic spreads (same period, different markets)
  - both at once, for example SYS Q2-2027 against DE Q3-2027

  Unlike the author's example screenshot, the outcome space is included.
- **E. Arbitrage checker (bonus):** using market prices only, look for mispricing between a quarter and its three months, and between a calendar year and its four quarters. Illiquid contracts may carry premiums for market makers who supply liquidity, so this view also indicates how liquid each contract is.
- **F. Click-through:** clicking a contract in A opens its history in C.
- **G. Model against history:**
  - For each contract, plot two percentiles of its market price:
    - on one axis, where it sits among delivered prices for the matching period in a user-chosen set of past years
    - on the other axis, where it sits in the model's outcome space
  - This combines a model view with a historical view.
  - The author's example covers only quarters and calendar years; more contract types should be included.
  - The rule for which past period matches a contract is defined in the PRD. For quarters and years it is simple: the same quarter or year in earlier years. Weeks, days and EFA periods need a rule.
- **H. Historical outcomes:** the distribution of past delivered prices for a contract and for a spread, over a sample period the user chooses. It is shown next to the signal plots. The author's example shows density curves for Q2, Q3 and the Q2–Q3 spread over 19 years.
- **Shared interface:** C, D and H live in one interface:
  - toggle between gross and net
  - add a second contract
  - show the spread
  - see the historical distributions

### Historical sample

The user chooses the sample period. No technique is applied to adjust for market regime or price level, by decision. A possible later refinement is to normalise past prices, for example by each year's price level, so that years from very different regimes (such as 2022) can be compared more fairly.

### Hooks for later

- **Adjusting stale forecasts (Module 2):** when a forecast is old relative to newer fundamentals (wind, inflow and so on), apply Module 2 sensitivities to adjust it. This applies to all of the signal views.
- **Other model sources:** the platform's own forecasts (Module 1, and Module 2-adjusted forecasts) behind the same model-source interface.

## Data access and demo mode

The professor's feedback calls for two data sources behind the same interface, so the examiner and the tests can run without the author's keys. The repository is public, so licensed data can't be committed. The design uses three sources behind one interface:

| Source | Who | Data |
|---|---|---|
| Live | A user with their own Volue key | Live API calls with that user's key |
| Demo | Approved users with a demo key | A stored database of real data the author fetched earlier; read-only |
| Constructed | Anyone; the tests | A small hand-built dataset committed to the repository, clearly labelled |

**Requirements for demo access:**
1. Access is restricted to approved users.
2. A pre-approved email address (the professor's) receives a demo key by email straight away, and the author is notified.
3. Other addresses trigger an approval request to the author, and a key is sent only once the author approves.
4. Demo keys expire and can be revoked, and are read-only.
5. The author's Volue key is never visible to anyone else. Demo use reads only the stored database and never makes live calls with the author's key.
6. Licensed data never enters the repository.

**Constructed data:**
- The constructed dataset serves as fixtures for the automated tests.
- It also lets the app start without any key, following the zero-config, fall-back-to-mock principle in the professor's `technology.md`.
- Real stored data remains the demo experience. The constructed data is a safety net, so a failed key flow never leaves the examiner with an empty app.

**Decided in architecture:**
- where the stored database is hosted and how a locally run app reaches it
- how keys are issued and checked
- the email service
- how the stored data is refreshed

## Data sources and terms

| Source | Used for | Terms |
|---|---|---|
| Volue API | Module 4 forecasts, market prices, historical spot prices; later production and fundamentals series for Modules 1, 2 and 5 | Through the author's work subscription. May be shared with the professor and other users the author approves; must not be published openly. |
| Nord Pool | Aggregated bid curves for Module 1 (2025-01-01 to 2025-02-13 only) | Free for academic use. Results and data may be shared unaltered with the professor and approved users. |
| NUCS API | Unavailability data (Modules 1 and 3) | Free, without restrictions. |
| JAO API | Flow-based data (Module 3) | Not yet checked. |

Consequence: no anonymisation is needed, but anything hosted or distributed must be restricted to approved users.

## Module 5: Optimal portfolio management (vision)

Proprietary and hedging portfolios built on Module 4's signals.

- **As-of transparency:** choose an as-of time, as in Module 4, with the same transparency about forecast issues and market prices.
- **Optional production portfolio (for hedging):**
  - Build a synthetic physical portfolio from Volue's production forecasts, using all weather scenarios and their mean.
  - Define shares of forecast production per technology (regulated and unregulated hydro, wind, solar, nuclear, biomass/CHP/other), for the Nordics in total or per price area.
  - Every component must use the same forecast issue as the price forecast, so the calculations are consistent.
  - Show intraday, intraweek and intrayear production profiles across the outcome space, for the full horizon or a chosen month, quarter or year.
- **Contract universe:**
  - Turn the production portfolio on or off. On gives the optimal hedging portfolio; off gives a purely financial proprietary portfolio.
  - Turn each contract family on or off: SYS, EPADs, UK, DE base/peak/off-peak, TTF gas, EUAs and API2 coal.
  - Optionally add custom profiled contracts such as power purchase agreements (PPAs), each defined by:
    - price area or SYS
    - delivery period
    - size
    - intraday, intraweek and intrayear profile
- **Signals:** power signals as in Module 4, with forecast prices from the same issue as the production series. Gas, EUAs and coal have no forecast, so their signal is zero, assuming those markets are efficient. They can still help manage risk.
- **Optimisation:**
  - Find the efficient frontier, including the minimum-variance and tangency portfolios.
  - Find the optimal portfolio for a user-defined risk aversion, for example with mean-variance (Markowitz-style) one-period selection.
  - With a production portfolio, calculate the optimal hedge ratio. Production weights presumably stay fixed, with their risk taken from the weather scenarios; this needs research.
  - Liquidity limits apply as in Module 4.
- **Mandate constraints (optional):**
  - the portfolio must be net short
  - no contract may be traded against its signal

  The point is to see what such constraints cost in expected utility.
- **Manual portfolios:** define or edit contracts by hand, as an alternative to the optimiser or as an adjustment after it. Compare the result with the optimal portfolio: where it sits against the frontier, and its VaR or PaR.
- **Risk measure:** one of:
  - observed market variance (for example the last 30 days, or the same contracts in earlier years)
  - the weather outcome space in delivery (power only)
  - a consistent weighting of both

  Transparency and editable parameters matter more than a particular method. If weather-based risk is used, contracts without weather scenarios (gas, coal, EUAs) may have to be excluded.
- **Matching delivery periods only:** each optimisation uses contracts with the same delivery period, for example only February 2027 contracts across all commodities. Mixing periods would favour far-out contracts with large signals and low observed volatility, and penalising signals by distance to delivery is out of scope for now. The interface must let the user choose which periods, and at what granularity, to optimise. One option is the finest contract granularity allowed by the liquidity limits along the whole curve.
- Only contracts not yet in delivery are used. Module 2 adjustments of out-of-date forecasts are a possible later addition.
- **Results:**
  - utility, risk/return, expected return, VaR (proprietary), and PaR per period and hedge ratios (hedging)
  - the expected payout profile through delivery, hedged against unhedged, across the outcome space; only the power part has weather scenarios
- **Reference:** Henney and Keers, "Managing Total Corporate Electricity / Energy Market Risks", especially its last parts.

## Module 6: Portfolio management simulator (vision)

Paper trading in real time without real money.

- **Virtual portfolios:** users create portfolios with a trading mandate, such as allowed products, a portfolio VaR limit or a net-short requirement. A production portfolio can optionally be added, as in Module 5, which makes it a hedging portfolio rather than a speculative one.
- **Multiple users:** each portfolio is protected by its owner's password, and all portfolios are visible to the other users.
- **Realism rules:**
  - Trades cannot be reverted or edited unrealistically once placed.
  - Trades cannot be placed in hindsight.
  - A contract can only be traded on a day when it actually traded in the real market.
  - Without live prices, an order placed during the trading day fills at that day's closing price and can be edited until the close.
  - An order placed outside trading hours fills at the next opening price and can be edited until the open.
- **Follow-up:** track performance and mandate compliance with relevant metrics and visualisations.
- **Later:**
  - rule-based benchmark strategies, for example using Module 5's optimal portfolios with set lead times per contract type
  - an AI- or LLM-managed portfolio

## Module 1: Short-term SYS forecast (vision; full methodology detail)

**Status:** not built this semester. The bid curve data covers only 2025-01-01 to 2025-02-13 (about 45 days), which limits in-sample training and out-of-sample validation. The aim is to test the method and buy more data if it looks promising.

**Data sources:**
- historical aggregated bid curves from Nord Pool
- most fundamentals from the Volue API, including net export flow forecasts (Volue also forecasts cross-border flows)
- unavailability and revision (UMM) data mainly from the NUCS API (Nordic Unavailability Collection System)

**Reference-state selection (open research question):** whether to use the most recent trading day's curve or something like the same day last week is unresolved and needs experiments. Hour-in-day patterns are captured by matching the reference-state hour.

**Supply-curve adjustment factors.** Each extends or contracts the relevant part of the curve, or shifts it:
- Seasonality: day-of-week and public-holiday patterns in market participation.
- Wind production changes.
- Solar (PV) production changes.
- Unregulated (run-of-river) hydro production changes.
- Balancing capacity market (CM) changes:
  - more CM-down → more must-run and less marginal-cost bidding
  - less CM-down → less must-run and more marginal-cost bidding
  - more CM-up → less available capacity
  - less CM-up → more available capacity

  Key challenge: first determine the change, then assign it to the right production technology.
- Revision/UMM-related availability changes across all technologies, including nuclear.
- Nuclear bidding behaviour within available capacity.
- CHP must-run production.
- Water value changes, derived with a regression/sensitivity method, shifting the regulated-hydro part of the curve. This needs its own technique.
- Thermal SRMCs beyond nuclear (gas, coal, biomass, CHP marginal-cost bidding).

**Demand-curve adjustment factors:**
- Seasonality: day-of-week, public-holiday and hour-in-day matching, as on the supply side.
- Temperature-related consumption. Open question: where in the curve do bids respond to temperature?
- Revision/UMM-related availability of large consumers.

**Calibration approach:** work with actual observed values for all factors and curves, and aim for the best combined fit to the observed curve changes. Start with assumed change models per factor, then test, diagnose, calibrate and improve. Once the in-sample fit is acceptable, run it out-of-sample as an actual forecast.

**Validation plan, decided 2026-12-10:**
- **Two tests:**
  - (a) a method test with actual fundamentals
  - (b) a forecast test with fundamentals forecasts as they were issued; Volue exposes every historical forecast issue
- **Baselines:** clearing the unadjusted reference curve, and Volue's own historical forecast issues. MAE-type error measures are accepted.
- **CRPS:** kept open, because the ensemble spans only weather uncertainty.
- **First-stage factors for the January–February 2025 window:** wind, temperature-driven demand, net exports and nuclear. In winter these matter more than solar and run-of-river, which deliberately departs from the professor's example.

**Output:** a distribution across weather ensemble members, not a point forecast.
- ECMWF 15-day is the primary input, but other weather models with other horizons may be added.
- The output is compared with daily and weekly contracts up to two weeks ahead.
- A skilled forecast can feed into Module 4 as a model source.

**Frontend needs:**
- interactive figures of the curves, and of cleared prices with the outcome space per time step
- high configurability: choice of reference state, and choice of weather input where available

**Beyond the first version:** Nordic bid identification and disaggregation into area-level curves; extension to CWE and Baltic areas; full area-level clearing.

**Positioning:** several vendors offer bottom-up forecasts, and a lighter top-down method is not necessarily expected to beat them. Its value is that it is lightweight, transparent and can be re-run internally when new information arrives.

## Module 2: Mid-term statistical model (vision)

A rolling statistical model based on recent history, with three user-configurable parameters:
- history length
- choice of explanatory variables
- a decay parameter that gives older observations less weight

The author's thinking on explanatory variables (inflow, temperature, thermal SRMCs and others) is in a work notebook and not elaborated here.

The model explains SYS forward price *changes* across all tradable contracts, from the W+3 weekly contract through months, quarters and calendar years. It takes over where Module 1's horizon ends. Longer horizons use statistics rather than supply and demand curves, because water values and reservoir hydro dispatch make fundamental curve modelling very complicated far ahead.

**Two purposes:**
1. Output sensitivities that can be used out-of-sample to estimate expected price moves as new information arrives after the latest market close, or after an earlier chosen baseline, and compare them with live market moves.
2. Show how each coefficient evolves over time per contract, so changing sensitivities become visible.

**Later:**
- use the coefficients to adjust computationally heavy vendor fundamental models in real time and compare the result with the live market (useful in Modules 4 and 5)
- extend from SYS to each Nordic price area, with area-specific models

## Module 3: Grid and availability (vision)

A Nordic map of all transmission network elements and production assets, with availability on a timeline the user can scrub along. It helps build intuition for likely grid bottlenecks combined with production pressure, which matters for area-level pricing. Consumption is better shown aggregated per price area, where realised series and vendor forecasts exist, than placed geographically.

An AI-powered assistant helps the user investigate grid bottlenecks and Flow-Based Market Coupling (FBMC).

**Data sources:** unavailability data mainly from the NUCS API; flow-based (FB) data from the JAO API (Joint Allocation Office).

**Later:**
- historical and vendor-provided future flow-based domains
- shadow-price analysis tools, and tools relating FB variables to fundamentals; the author has existing work code for these
- extending the AI assistant to reason over domains, shadow prices, FB variables and forward-looking grid availability together

## Dropped concept: news synthesizer

The original (2026-09-20) draft brief included a news synthesizer that would explain price changes from news text and fundamentals. The author has dropped it entirely; it should not appear in later scope, even as a parked idea.

## Course context and tech stack

- The professor's feedback: Python is right for the calculations. The course's default setup (Supabase, Vercel, Docker and so on) is not a requirement. Choose the simplest stack that works for the application, and justify the choice.
- The professor's reference architecture (`technology.md`) describes:
  - FastAPI, Next.js, Caddy, Postgres/Supabase, Redis and Docker Compose, deployed on Railway
  - feature flags and an environment-variable table for keys
  - a zero-config principle where the app falls back to mock data when keys are missing

  It is a starting point for the architecture, not a mandate.
- The course's setup guide (textbook appendix A, kept local for copyright reasons) describes a default toolchain:
  - Claude Code with MCP servers
  - Python with `uv`
  - a Node.js frontend
  - Supabase
  - Docker
  - GitHub Actions
- The assessment (part 1) weights:

  | Criterion | Weight |
  |---|---|
  | Process and AI governance | 30 % |
  | Functionality and scope | 20 % |
  | QA and testing | 15 % |
  | Design and UX | 10 % |
  | Code quality and architecture | 10 % |
  | README and runnability | 10 % |
  | Repository tidiness | 5 % |

  The examiner runs the app from the README on a clean machine. The README should link to the planning documents in `.docs/`.

## Team and process context

Solo build, run through the full BMAD Method flow (brief → PRD → architecture → epics and stories → implementation) as if there were several contributors. Decisions are recorded in this brief's decision log (`.memlog.md`), and each working session is logged in `.logs/`. The professor and teaching staff may follow the repository. Branches, pull requests and issues are used as the build progresses.

## Open items

- Stitching method (random resampling or an alternative); the author will check colleagues' practice.
- The rule for matching past periods to weeks, days and EFA periods in views G and H.
- Volue availability and series names for UK closes, FX rates, TTF, EUA and API2, and DE single-day peak/off-peak contracts.
- How cross-market spreads handle differing calendars and peak definitions.
- Demo access mechanism and hosting of the stored database (architecture).
- The final hand-in date (to be confirmed with the professor).
- Whether to commit the course textbook appendix (currently kept local for copyright reasons).
- Module 1 research questions: reference-state lead time, and where temperature-responsive demand bids sit in the curve.
