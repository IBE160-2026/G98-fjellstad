# PRD input extract: Module 4 (Products & Signals)

Working extract for the PRD. Not a deliverable. Compiled 2026-12-15 from:

| Key | Source |
|---|---|
| **BR** | `.docs/planning-artifacts/briefs/brief-power-market-insight-platform-2026-09-27/brief.md` (status: final) |
| **AD** | `.../brief-power-market-insight-platform-2026-09-27/addendum.md` (status: final) |
| **FB** | `.../brief-power-market-insight-platform-2026-09-27/tilbakemelding-product-brief.md` (professor, 2026-10-06, on the *Module 1* brief) |
| **TE** | `.docs/planning-artifacts/architecture/technology.md` (professor's reference architecture: Pytagoras website v2) |
| **SV** | `docs/course/sensorveiledning-ibe160-del1.md` (examiner guidance, part 1) |
| **ML** | `.../brief-power-market-insight-platform-2026-09-27/.memlog.md` (decision log; entry = line number) |

Terminology follows the brief: *signal*, *outcome space*, *signal relative to weather risk*, *as-of time*, *stitching*, *liquidity limits*, *delivered price*, *live / demo / constructed* sources, views **A–H** (E = bonus).

---

## 1. Product purpose, target users, form factor, delivery context

- **Purpose (BR Exec Summary):** answer, for many contracts at once, whether the market prices a financial power contract above or below what fundamentals suggest, how large the gap is relative to weather risk, and what history says. Today spread across vendor platforms, spreadsheets and the analyst's head.
- **Module 4 core comparison (BR):** market prices of financial power contracts (SYS, Nordic price areas, DE, UK) vs two references: (1) Volue fundamental price forecast across its full weather outcome space, (2) prices actually delivered in past years.
- **Signal semantics (BR, AD):** market above model = sell signal; below = buy signal. Ranked by size relative to weather risk.
- **Positioning caveat (BR What Makes This Different; ML 31, 34):** no data advantage claimed; no claim signals are profitable; signals only as good as Volue's forecast, which is not verified. "A gap between market and model is a prompt to investigate, not a reason to trade."
- **Differentiators (BR):** three references in one place (market, full outcome space, delivered history); risk-aware and reproducible; owned and extendable (swappable model source; editable conventions: contract calendars, liquidity limits, UK specifics).
- **Primary users (BR Who This Serves):** the author and professional colleagues in Nordic power trading and hedging (portfolio managers who hedge or trade power). One user type for analysis (FB difficulty table: "Én brukertype").
- **Secondary audience (BR):** IBE160 examiner/professor; handed in 15 Dec 2026; development continues; examiner asked to assess the repo in its latest version; examiner must be able to run the app from the README using demo access.
- **Implied secondary roles (BR, AD Data access):** demo user (approved, holds demo key), live user (own Volue key), the author as approver/admin (receives approval requests and notifications).
- **Form factor (BR The Solution):** web application. Figures interactive throughout.
- **Platform context (BR):** Module 4 of six planned modules; built solo for IBE160 (autumn 2026) to a professional bar; author expects to use it at work.
- **Why Module 4, not Module 1 (BR Exec Summary; ML 51):** Module 1 research-heavy, only 45 days of bid curve data, would take time from learning AI-assisted app development. Deliberate departure from professor's recommendation; must stay documented (SV criterion 2: deviations from proposal explained).
- **Delivery in stages (BR Scope; ML 71):** each stage leaves the app runnable; order by technical dependencies, set in architecture/epics. Stage 1 = thin end-to-end slice: one market, as-of selection, signal overview (A), one contract over time (C), running in demo mode.

## 2. Core user flow (BR The Solution; ML 66)

1. **Choose a market and a time.** SYS, a Nordic price area, DE or UK; as-of time (default now). App uses latest issue of each forecast model and latest market close before that time, and shows which ones it used.
2. **Read the signal overview** (A), plus a second overview placing each contract in model outcome space and historical record (G).
3. **Follow one contract through time** (C): market vs model with outcome space, gross/net toggle, next to distribution of past delivered prices for a user-chosen sample period (H).
4. **Compare two contracts** (D): spread across time, markets or both, with outcome space and history.
5. **Check the forward curve** (B): market forward curve vs model, or market only for TTF/EUA/API2; compare with an earlier date.

## 3. Module 4 capabilities by view (candidate functional requirements)

IDs are provisional for the PRD author. Source in brackets.

### Global / as-of selection (GL)

- **GL-1** User selects a market: SYS, any Nordic price area, DE, UK. [BR flow 1; AD Markets]
- **GL-2** User selects an as-of time; default is now / "as recent as possible". [BR flow 1; AD View A]
- **GL-3** For the as-of time, the app uses the latest issue of each forecast model published before that time. [BR flow 1, Success; AD As-of]
- **GL-4** For the as-of time, the app uses the latest market close before that time; closing price is default; open, high, low also available. [AD Market prices]
- **GL-5** The app shows which forecast issue of each model and which market price (type and timestamp) it used. [BR Success; AD Market prices, View A]
- **GL-6** The app indicates which data source is active; constructed data is clearly labelled as constructed. [BR Data access; AD Data access]
- **GL-7** Figures are interactive: where a point/curve stands for a specific contract or past outcome, the user can see what it is and click through to its history. Which links to build is a PRD/UX decision. [BR Key views; AD Interactivity]

### A. Signal overview

- **A-1** For the chosen market and as-of time, list every tradable contract not yet in delivery. [BR; AD Views, Delivery status]
- **A-2** "Tradable" = within the user's liquidity limits; limits are editable by the user and may differ by market. Defaults: months ≤ 6 months ahead, quarters ≤ 3 years, calendar years ≤ 5 years. [BR Success; AD Liquidity limits]
- **A-3** Contract types covered: calendar years, quarters, months, weeks, days; peak and off-peak; UK EFA months, quarters, seasons with UK peak definition. [BR Scope; AD Contract types]
- **A-4** Per contract show the signal = market price − forecast mean (same market, same delivery period), with buy/sell direction. [AD Signal definition]
- **A-5** Per contract show the weather outcome space (percentiles or similar). [AD Signal definition]
- **A-6** Per contract show signal relative to weather risk = signal ÷ standard deviation of the weather outcome space; used as risk/reward ranking. [AD Signal definition; BR Differentiators: "ranked relative to weather risk across all markets and contract types"]
- **A-7** Screen states the forecast issues and market prices used. [AD View A]
- **A-8** Clicking a contract opens it in C (= view F). [AD Views F]

### B. Forward curve

- **B-1** For a power market or commodity, show the market forward curve at the as-of time. [AD View B]
- **B-2** For power markets, show the model (mean) and outcome space for matching periods. [AD View B]
- **B-3** User can compare with the curve on an earlier date. [BR flow 5; AD View B] (Unclear whether the model curve is also shown for the earlier date; see Gaps.)
- **B-4** TTF gas, EUAs, API2 coal: market curve only (no forecast). [BR flow 5; AD Markets]
- **B-5** Only contracts not yet in delivery. [AD Delivery status]

### C. Contract over time

- **C-1** Follow one contract through time: market vs model with outcome-space percentiles. [AD View C]
- **C-2** Works for contracts not yet in delivery and for contracts in or past delivery; for delivered contracts the delivered price is also shown. [AD View C; AD Delivery status]
- **C-3** Gross mode: price levels (market, model mean, outcome space). [AD View C]
- **C-4** Net mode: signal, with model mean as baseline and outcome space around it ("makes timing easier to judge"). [AD View C]
- **C-5** Shared interface with D and H: toggle gross/net, add a second contract, show the spread, see historical distributions, without changing screens. [BR Key views; AD Shared interface]

### D. Spreads

- **D-1** Same as C for the difference between two contracts. [AD View D]
- **D-2** Spread types: time spreads (same market, different periods); geographic (same period, different markets); both at once (e.g. SYS Q2-2027 vs DE Q3-2027). [AD View D]
- **D-3** Includes the outcome space of the spread (unlike the author's example screenshot). [AD View D] Requires consistent scenario pairing across the two legs (AD Stitching hard requirement).
- **D-4** Allows contracts in or past delivery. [AD Delivery status]
- **D-5** Cross-market spreads with differing calendars/peak definitions (e.g. UK vs Nordic) handled pragmatically; exact rule set in the PRD. [AD Cross-market; ML 65]

### F. Click-through

- **F-1** From any contract in A straight to its history in C. [BR; AD View F]
- **F-2** H → C: each past outcome in a historical distribution shows which year/period it was; clicking opens that delivered contract in C, to see how market and model developed before delivery. [AD Interactivity; ML 83]
- **F-3** G → C given as example of the same principle; PRD and UX decide which links are worth building. [AD Interactivity]

### G. Model against history

- **G-1** For each contract (not yet in delivery), compute the percentile of its market price within the model outcome space. [AD View G]
- **G-2** For each contract, compute the percentile of its market price among delivered prices for the matching period in a user-chosen set of past years. [AD View G]
- **G-3** Plot both percentiles on two axes (scatter). [AD View G; ML 70]
- **G-4** Include more contract types than the author's example (which only had quarters and calendar years). [AD View G; ML 70: "all contract types"]
- **G-5** Matching-period rule: quarters and years = same quarter/year in earlier years; weeks, days and EFA periods need a rule, defined in the PRD. [AD View G; AD Open items]
- **G-6** User chooses the historical sample period. [BR Scope; AD Historical sample]

### H. Historical outcomes

- **H-1** Distribution of past delivered prices for a contract over a user-chosen sample period. [BR; AD View H]
- **H-2** Same for a spread. [AD View H]
- **H-3** Shown next to the signal plots (part of the C/D/H shared interface). [AD View H; ML 70]
- **H-4** Each past outcome shows when it happened and opens in C (F-2). [BR Key views; AD Interactivity]
- **H-5** No regime or price-level adjustment of history; user controls history only through the sample period. [AD Historical sample; BR Out of scope; ML 73]
- Reference illustration: density curves for Q2, Q3 and the Q2–Q3 spread over 19 years. [AD View H]

### E. Arbitrage checker (bonus, if time allows)

- **E-1** Using market prices only, check a quarter against its three months. [BR; AD View E]
- **E-2** Check a calendar year against its four quarters. [BR; AD View E]
- **E-3** Also serves as an indicator of contract liquidity (illiquid contracts may carry market-maker premiums). [BR Scope; AD View E; ML 71]

**Candidate FR count:** GL 7, A 8, B 5, C 5, D 5, F 3, G 6, H 5, E 3 (bonus). Data layer and demo access requirements follow in sections 4–5.

## 4. Data layer

### 4.1 Sources and interface (BR Data access; AD Data access)

- One data interface, three sources:

| Source | Who | Data |
|---|---|---|
| Live | user with own Volue key | live Volue API calls with that user's key |
| Demo | approved users with demo key | stored database of real data the author fetched earlier; read-only |
| Constructed | anyone; the tests | small hand-built dataset committed to repo, clearly labelled |

- Constructed data = test fixtures + lets the app start with no key (zero-config/mock-fallback from TE); safety net so a failed key flow never leaves the examiner with an empty app. Real stored data remains *the* demo experience. [AD; ML 76–77]
- **Model source behind its own interface** so Module 1/2 forecasts can later replace or join Volue's. [BR Forecasts; AD Hooks]
- **Data sources and terms (AD):** Volue API (forecasts, market prices, historical spot prices) via the author's work subscription; may be shared with the professor and approved users; must not be published openly. Consequence: no anonymisation needed; anything hosted or distributed restricted to approved users. Nord Pool / NUCS / JAO are not Module 4 sources.

### 4.2 Forecast input (AD Forecast input; ML 54, 59)

| Model (priority order) | Horizon | Scenarios | Resolution | Issued | Example series |
|---|---|---|---|---|---|
| EC00/EC12 ensemble | ~15 days | ~50 | 15 min | ~hourly | `pri no2 spot ec00ens €/mwh cet min15 f` |
| EC monthly | ~46 days | ~100 | 15 min | daily | `pri no2 spot ecmonthly €/mwh cet min15 f` |
| Long-term weather years | to end of 5th calendar year incl. current | ~30 | hourly | ~every 2 weeks; different days for Nordic vs continental | `pri no2 fwd weather30 €/mwh cet h f` |

- Figures approximate (author's recollection); **to be confirmed in the PRD**.
- Forecasts generally in EUR, including UK. Series names suggest CET time zone.
- Standard naming convention across areas expected, keeping cost of adding markets low.

### 4.3 Stitching rules (BR Forecasts; AD Stitching; ML 57)

- Overlap rule: where models overlap, the one with highest resolution and precision wins (i.e. EC ens > EC monthly > weather30).
- Scenario sets differ, no natural partner across stitch points; meteorological consistency across the stitch point not achievable.
- **Method open:** random resampling of scenario paths (leading candidate, gives up persistence); alternatives rank pairing, or percentile combination weighted by hours. Author will check colleagues' practice.
- **Hard requirement:** stitching consistent across all series stitched together (prices now; production etc. later) — same forecast issues and same scenario pairing.
- **Reproducibility:** same inputs and settings → same outcome space (e.g. fixed random seed). [BR Success Correctness]

### 4.4 As-of logic (BR flow 1; AD As-of, Market prices)

- Latest issue of each model published before the as-of time; latest market close before the as-of time.
- Shown to the user. In the vision, as-of becomes Module 6's rule against trading in hindsight (BR Vision).

### 4.5 Market price rules (AD Market prices; ML 55, 58)

- From Volue API, all markets (SYS, Nordic areas, DE, UK). No redistribution problem within the terms above.
- Close is default; open/high/low available; app shows which is used and when from.
- No live intraday prices (BR Out of scope).
- TTF gas, EUA, API2 coal for view B (market only); availability via Volue to be confirmed in the PRD (BR Not yet decided).

### 4.6 Units and currency (AD; ML 58)

- Forecasts EUR (incl. UK). UK closes believed GBP-only → converted to EUR; source and time of the FX rate stated to the user. FX availability via Volue to be confirmed.
- Currency conversion is in the tested calculation logic (BR Success Correctness).

### 4.7 Calendars (AD Markets and contracts; BR Problem; ML 65)

- Contract periods: CAL, Q, M, W, D; peak/off-peak; DE peak/off-peak believed to go down to single days (to be confirmed).
- UK: EFA months, quarters, seasons; UK peak definition.
- Peak hours differ by market (definitions not given in sources).
- DST days have 23 or 25 hours; must be handled in contract hours and averaging (tested).
- Averaging forecasts over a delivery period is listed as tested calculation logic (BR Success Correctness); the exact weighting is not stated.

## 5. Demo access and data-licensing requirements (BR Data access, Success; AD Data access; ML 62, 68)

- **DA-1** Access to demo (real stored) data restricted to approved users.
- **DA-2** A pre-approved email (the professor's) gets a demo key by email immediately; the author is notified.
- **DA-3** Other addresses trigger an approval request to the author; key sent only after approval.
- **DA-4** Demo keys are read-only, expire and can be revoked.
- **DA-5** The author's Volue key is never visible to anyone else; demo use reads only the stored database and never makes live calls with the author's key.
- **DA-6** Licensed data never enters the repository (repo is public; stays public through assessment, may go private afterwards — ML 60, 63).
- **DA-7** Live data only for a user who supplies their own valid Volue key. [ML 68]
- **DA-8** App starts with no key on constructed data, clearly labelled. [BR; AD]
- Decided in architecture, not PRD: DB hosting and how a locally run app reaches it; key issuing/checking; email service; stored-data refresh. [AD Decided in architecture]

## 6. Success criteria and explicit non-criteria (BR Success Criteria)

**Functionality**
- Core flow steps 1–5 and views A–D, F–H work end to end in demo mode for every market in scope (SYS, Nordic areas, DE, UK).
- For any as-of time, app shows which forecast issue of each model and which market close it used, and these are the latest available before that time.
- Signal overview shows only contracts not yet in delivery and within the user's liquidity limits; user can edit those limits.

**Correctness**
- Automated tests on small constructed cases with hand-calculated answers cover: as-of selection; contract periods and peak/off-peak hours (incl. 23/25-hour days and UK EFA calendars); averaging forecasts over a delivery period; stitching; currency conversion; signals and signal relative to weather risk; spreads; historical percentiles.
- Stitching reproducible; all stitched series use the same forecast issues and scenario pairing.
- Author cross-checks a sample of contracts, markets and dates against independent calculations and records which checks were made and what they showed.

**Runnability and security**
- Fresh clone + README → app starts; with a demo key the stored real data is visible.
- Author's Volue key and licensed data never in repo; demo use never triggers live calls with author's key; demo keys expire and can be revoked.
- Automated tests run with one command, and in CI on every push.

**Process**
- Requirements traceable brief → PRD → architecture → stories → code; AI-assisted work documented in session logs and decision logs.

**Explicit non-criteria**
- Forecast accuracy / skill of Volue's forecast is not a criterion (BR Success, Scope).
- No speed/performance targets and no "X minutes to run" target; user found these over-specific, too early to know API/DB bottlenecks (ML 64). Criteria must be checkable without being over-specified (ML 64, FB "Endre").
- Profitability of signals not claimed (BR).

## 7. Non-functional / cross-cutting concerns

- **Security/secrets:** Volue key(s) never exposed; licensed data never committed; demo keys read-only/expiring/revocable; no personal data beyond approval emails (FB difficulty table: "Ingen personopplysninger" — but the email allowlist/approval flow now stores emails). [BR; AD; FB; SV 3, 7]
- **Reproducibility:** deterministic stitching (seed); full transparency on forecast issues, market close/type/time, FX source/time. [BR; AD]
- **Testability:** constructed fixtures with hand-calculated answers; one-command test run; CI on every push. [BR Success; FB Adjust]
- **Runnability:** zero-config start without keys (constructed data); README run on clean machine; demo access for real data. [BR; AD; TE §1; SV 6]
- **Interactivity:** hover identification and click-through on figures. [BR; AD]
- **Extensibility:** swappable model source; standard series naming keeps adding markets cheap; conventions editable (calendars, liquidity limits, UK specifics). [BR; AD]
- **Staged delivery:** each stage leaves the app runnable. [BR Scope]
- **Stability (SV 2):** app should withstand normal use, wrong input and repeated actions without crashing.
- **UX quality (SV 4):** consistent visuals, clear navigation, understandable feedback/error/empty states, basic accessibility (contrast, keyboard navigation, alt text, form labels), relevant screen sizes. Visual design decided in UX phase (BR).
- **Data handling scale (FB difficulty table):** large volumes of time-series data must be stored and handled (scenario-level forecasts per issue).

## 8. Out of scope, later modules, hooks Module 4 must not block

**Out of scope this semester (BR Scope)**
- Modules 1, 2, 3, 5, 6.
- Using Module 2 sensitivities to adjust out-of-date forecasts.
- Platform's own forecasts; verifying Volue forecast skill.
- Adjusting historical prices for market regimes (possible later refinement: normalise by each year's price level — AD Historical sample).
- Live intraday market prices.
- News synthesiser: dropped entirely, must not appear even as a parked idea (AD; ML 23).

**Hooks Module 4 must not block (BR Vision; AD Hooks)**
- Model-source interface: Module 1 forecasts and Module 2-adjusted forecasts plug in behind it.
- Module 2 adjustment of out-of-date forecasts, applicable to all signal views.
- Stitching consistency extends to production and other series (Module 5 uses production forecasts from the same issue and pairing).
- As-of discipline reused in Module 5 (same transparency) and Module 6 (no hindsight trading).
- Access control reused across modules (Module 6: password-protected, mutually visible portfolios).
- Liquidity limits reused in Module 5.
- Module 5 contract universe adds TTF, EUA, API2, custom PPAs; signals for gas/EUA/coal = 0.
- Modules 1/2 eventually extend beyond SYS to areas Modules 4–6 already cover.
- Tentative order after Module 4: 5, 2, 6, 3, 1 (BR Vision).

## 9. Course / examiner requirements the PRD must satisfy

From FB (professor) — note FB was written on the *Module 1* brief; its general points carry over:
- **Checkable success criteria** ("Endre"): concrete, measurable; plus functional criteria for the dashboard. For Module 4 accuracy metrics no longer apply (ML 64), so checkability rests on functional + correctness criteria.
- **Separate what is built from what is investigated** (FB Gjennomførbarhet, BMAD-flyten: "PRD-en må skille mellom det som skal bygges og det som skal undersøkes"). Relevant: stitching method, Volue series availability, matching rules.
- **Minimal version that will surely finish, rest in clear stages** (FB Vanskelig). BR stage 1 thin slice answers this; PRD should make the stages/MVP boundary explicit.
- **Requirements concrete enough to become test cases** (FB §2 criterion 3).
- **Users and use situations clear enough to design around; key screens/flows sketched** (FB §2 criterion 4).
- **Runnable without author's keys, paid accounts or own infrastructure** (FB criterion 6, "Stor risiko"): demo dataset + demo mode planned before architecture. Note tension: demo path depends on a hosted DB + email key flow (author's infrastructure); constructed data is the no-infrastructure fallback.
- **Plan for where secrets, demo data and docs live; README links `.docs/`** (FB criterion 7).
- **Document controls of AI-generated code** so the examiner sees how it was checked (FB Kontroll: OK; "Dokumenter kontrollene").
- **Data source terms written down** (FB suggestion 2) — done in AD.
- Claude Code needs precise instructions for niche APIs (Volue) and domain logic (FB Egnet for Claude Code: "Risiko") → PRD precision on domain rules matters.

From SV (examiner guidance):
- Weights: process & AI governance 30%, functionality & scope 20%, QA & testing 15%, design & UX 10%, code quality & architecture 10%, README & runnability 10%, repo tidiness 5%.
- **Traceability plan → code** (criterion 1): functions traceable to requirements and stories; deviations from plan explained; planning docs used and updated, not generated once. → stable FR IDs and change log in PRD help.
- **Core flows from proposal/README work end to end** (criterion 2); omitted/changed items described and justified.
- Examiner tests wrong input and unexpected use (SV §3 step 4) → input validation/error handling requirements.
- **Tests runnable per README, testing meaningful logic**; documented manual tests/test plans where automation is not appropriate; evidence of code review and fixes to AI code (criterion 3).
- **README** (criterion 6): description, prerequisites with versions, copy-paste install/run commands, env vars with `.env.example`, test data/test users, how to run tests, folder overview, links to planning docs. ~15–20 min effort budget for the examiner to get it running.
- **Repo** (criterion 7): no secrets, `.env`, build artifacts, `node_modules`/`venv`.
- Warning signs: planning docs describe a different app than delivered; README commands fail; tests trivial.
- Note: SV §3 step 2 says the examiner checks out the last commit before the deadline and ignores later changes; BR asks the examiner to assess the latest version. Not a PRD content issue, but a known tension.

## 10. Technology guidance (constraint-like; belongs in a PRD addendum, not the PRD)

From TE (reference architecture of another app; "starting point, not a mandate" — BR, AD, FB criterion 5):
- **Zero-config / mock-fallback:** every external integration falls back to deterministic mock responses when keys are missing; app runs with zero secrets locally and never fails hard on a missing key. (Adopted in AD as the constructed source.)
- Feature flags in two layers (backend `FEATURE_*`, frontend `NEXT_PUBLIC_FEATURE_*`).
- Env-var table with secret/non-secret/optional classification; `.env.example`; never secrets in `NEXT_PUBLIC_*`; app refuses to start outside local with empty/default secrets.
- Allowlist pattern `ADMIN_EMAILS` (analogous to the pre-approved demo email list); email via Resend with mock logging when key missing.
- Short-lived signed tokens (Ed25519 JWT, JWKS); per-IP rate limiting on auth routes (relevant to demo-key request endpoint).
- Seeding on startup; demo accounts only in local/dev/test/ci.
- Stack: Python ≥3.11 with uv; FastAPI + Uvicorn; SQLAlchemy 2 async + Alembic; Pydantic; Next.js/React/TypeScript, Tailwind, shadcn/ui, TanStack Query; Recharts for charts; Postgres (Supabase in prod); Redis cache; Caddy proxy; Docker Compose locally; Railway hosting; GitHub Actions.
- Tests: pytest (+ asyncio, xdist, in-memory SQLite); Vitest; Playwright e2e.
- FB: Python right for calculations; course default (Supabase, Vercel, Docker…) not a requirement; choose simplest stack that works and justify it. Course appendix A default toolchain: Claude Code + MCP, Python/uv, Node frontend, Supabase, Docker, GitHub Actions (AD).

## 11. Open questions already listed in sources

From BR *Not yet decided* and AD *Open items*:
1. Tech stack (architecture).
2. Stitching method: random resampling vs rank pairing vs hour-weighted percentiles; author to check colleagues' practice.
3. Demo access mechanism, DB hosting, key issuing, email flow, data refresh (architecture).
4. Exact Volue series names; availability via Volue of UK closes, FX rates, TTF/EUA/API2 prices, DE single-day peak/off-peak contracts — **to be confirmed during the PRD**.
5. Matching-past-period rule for weeks, days, EFA periods in G and H — **defined in the PRD**.
6. Cross-market spreads with differing calendars/peak definitions — **PRD decides the rule**.
7. Forecast model figures (horizon, scenarios, resolution, issue schedule) — **confirmed in the PRD**.
8. Which interactive links (beyond A→C, H→C) are worth building — PRD and UX.
9. Visual design (UX phase).
10. Final hand-in date (now stated as 15 Dec 2026 in BR; AD still lists it as open — minor inconsistency).
11. Whether to commit the course textbook appendix.
(Module 1 and Module 5 research questions are out of Module 4 scope.)

## 12. Gaps: what a PRD needs that the sources do not settle

Grouped; each is a candidate discovery question.

**Domain calculation rules**
1. **EPAD signal definition.** Sources say "Nordic price areas (EPADs)" but EPADs are quoted as area-minus-SYS differentials. Is the signal for an EPAD = EPAD price − mean(area forecast − SYS forecast), using paired scenarios for the outcome space? Or is the area contract shown as SYS + EPAD vs area forecast? Does the same apply to G/H history (delivered area − SYS)?
2. **Contracts in delivery (C, D).** For a contract part-way through delivery, is the model value = realised spot for elapsed hours + forecast for the remainder (hour-weighted)? What is the market price then? Not stated.
3. **Delivery-period averaging.** Time-weighted (hour/15-min) arithmetic mean over the delivery period? How are 15-min and hourly resolutions combined? Is the signal computed per scenario then averaged?
4. **Delivered price definition and source.** Which spot reference per market (SYS system price, area day-ahead, EPEX DE day-ahead, UK: N2EX/EPEX UK day-ahead or other)? Handling of the 2025 move to 15-min MTU. History depth available (example shows 19 years) and whether all markets/areas have it.
5. **Peak definitions per market.** Sources only say "differ by market". Need explicit Nordic, DE and UK peak hours, UK EFA block calendar and season boundaries, and time zone (CET vs UK local) per market.
6. **Outcome space presentation.** Which percentiles (e.g. P5/P25/P50/P75/P95?), mean vs median as centre, standard deviation definition (population vs sample; over period-average scenarios).
7. **Horizon coverage.** What if the forecast does not cover the full delivery period (e.g. CAL+5 beyond weather30 end, or after last issue)? Exclude, truncate, or flag?
8. **Stitching details** beyond method: number of stitched paths when scenario counts differ (50/100/30); whether the seed is fixed globally or per as-of; whether stitched outcomes are cached; exact priority rule when "highest resolution" and "most precise" disagree.
9. **Arbitrage (E) rule.** Hour-weighted comparison of Q vs months and CAL vs quarters? Threshold/tolerance? Which price (close/bid-ask)? How is liquidity indicated?

**Time series and as-of mechanics**
10. **Time axis of C/D.** One point per trading day (daily close paired with the latest forecast issue before that close)? Or per forecast issue? How are no-trade days / missing closes shown?
11. **Market price staleness.** If a contract has not closed/traded recently, is the last close used regardless of age, flagged, or excluded?
12. **As-of time zone and granularity** (date only vs date-time; CET vs local) and earliest supported as-of time.
13. **B comparison date.** Does the earlier-date comparison show the model (and outcome space) as of that date too, or only the market curve?

**Contract universe and liquidity**
14. **Per-market contract list.** Which contract types actually exist per market (e.g. SYS/EPAD weeks and days? EPAD availability per area and tenor? UK monthly vs EFA months?), and their identifiers/naming.
15. **Liquidity-limit defaults** for weeks, days, peak/off-peak and UK EFA (only M/Q/CAL defaults given). Are limits persisted (per user, per browser) or per session?
16. **Default sort/ranking in A** (by |signal/std|? by contract date?) and any filters (contract type, peak/base).
17. **Matching-period rule for G/H** for weeks (ISO week number? same calendar dates?), days (same weekday/date? holidays?), EFA periods, and peak/off-peak.
18. **Cross-market spread rule** (e.g. UK EFA quarter vs Nordic calendar quarter; differing peak hours; GBP→EUR at which time).

**Data scope and access**
19. **Demo database coverage.** Which markets, contracts, date range and forecast issues are stored (hourly EC ens issues × scenarios × areas is large)? This bounds which as-of times work in demo mode and how "every market in scope" is tested.
20. **FX details:** rate source, fixing time, whether UK can also be displayed in GBP.
21. **Live mode scope:** how a user supplies their own Volue key (UI field, env var?), whether it is stored, and whether live mode must be demonstrable to the examiner.
22. **Approval workflow UX:** how the author approves/revokes (email link, admin page?); key lifetime default; what a demo user sees when the key expires; whether a key binds to one person/device.
23. **Constructed dataset scope:** which markets/contracts it covers, and whether all views must work on it (so the no-key app is not empty for any view).

**Non-functional and UX**
24. **Responsiveness:** no performance targets wanted (ML 64), but a qualitative expectation (e.g. loading indicators, async computation of stitching) may still be needed.
25. **Error/empty states** (no data for as-of, series missing, key invalid/expired) — required by SV criteria 2 and 4 but unspecified.
26. **Target devices/screen sizes and accessibility level** (desktop-only acceptable for traders?).
27. **Export/sharing** of results (CSV, image) — not mentioned; confirm out of scope.
28. **Cross-check record format/location** for the author's manual verification (success criterion) and documented manual test plan (SV criterion 3).
29. **Stage boundaries:** which FRs belong to stage 1 vs later stages, and what counts as "Module 4 complete" if time runs short (FB: minimal version that surely finishes).
