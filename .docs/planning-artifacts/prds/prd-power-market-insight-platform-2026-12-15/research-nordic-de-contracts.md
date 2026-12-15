# Research: Nordic and German power futures contract rules

**Purpose:** input to the PRD (the contract universe, delivery-hour rules, DST and settlement rules for the app's realisation and forward-curve logic)
**Researched:** 2026-12-15
**Method:** primary exchange documents (contract specifications, benchmark statements, settlement procedures, migration material), downloaded and read in full where possible. Secondary sources are marked as such. Source IDs [S1]–[S14] are listed at the end.

---

## 0. Venue landscape (important context)

| Venue | Status (Dec 2026) | Relevance |
|---|---|---|
| **Nasdaq Commodities** (Nasdaq Oslo ASA / Nasdaq Clearing AB) | **Discontinued.** Euronext bought the Nordic power futures business (closing 23 June 2025). Open positions migrated to Euronext Clearing over the weekend of **13–15 March 2026**. Nasdaq delisted **all** commodity products effective **30 April 2026** [S5]. The service withdrawal date was 30 June 2026 [S4]. | The source of all historical Nordic futures data up to March 2026. Volue series named `... clo nasdaq ...` cover this period. |
| **Euronext Nord Pool Power Futures** (traded on Euronext Amsterdam/Optiq, cleared by Euronext Clearing) | **The main Nordic venue since 16 March 2026.** Full SYS and EPAD suite [S1][S2][S3]. | The Nordic contract rules from March 2026 onward. Check whether Volue keeps the `nasdaq` label or adds new `euronext` series (see §6). |
| **EEX** (Leipzig, cleared by ECC) | Lists **Nordic System Price** futures (Week/Month/Quarter/Year) and **Nordic zonal futures**: outright area-price futures (NO1–NO5, SE1–SE4, FI, DK1, DK2), not EPADs. "Implied EPADs" trade as a SYS-vs-zonal spread [S7b][S8]. Also the main venue for **German power (Phelix-DE)** [S8]. | German contract rules. A possible second source of Nordic prices, but these are a different instrument type (zonal outright, not EPAD). |

Nasdaq DS (deferred settlement) futures and Nasdaq German power were **not** migrated. DS positions were net flat, and German open interest was zero [S6].

---

## A. Nordic

### A1. SYS (Nordic System Price) futures: which contracts exist

**Euronext (current, spec dated 2 Nov 2026 [S1]):** base load only. There are no peak and no weekend contracts.

| Tenor | Code pattern | Series listed at any time | First trading | Expiration Day | Cascading |
|---|---|---|---|---|---|
| Day | `NSBD[DDMM]-[YY]` | 9 | 9th calendar day before delivery | Last bank day before the delivery day (orders cancelled 12:00 CET/CEST) | None |
| Week | `NSBW[WW]-[YY]` | 7 | 1st bank day of the 6th week before delivery | **Last day of the delivery period** | None |
| Month | `NSBM[MMM]-[YY]` | 7 | 1st bank day of the 6th month before delivery | **Last day of the delivery period** | None |
| Quarter | `NSBQ[Q]-[YY]` | 8–11 | 1st bank day of the 2nd year before delivery | Last bank day before delivery | Into the 3 months |
| Year | `NSBY-[YY]` | 10 | 1st bank day of the 10th year before delivery | 3rd bank day (inclusive) before delivery | Into the 4 quarters |

The bank-day calendar for trading is **Bank Days in Norway**. Clearing follows the ECB T2 calendar. Currency is EUR, the tick is 0.01, and the lot is 1 MW.

**Nasdaq (historical, final spec effective 30 Apr 2026 [S5]; 2020 spec [S13]):** the Nordic quotation list was also **base only**: Days 9, Weeks 7, Months 7, Quarters 8–11, Years 10. It had two product families:
- **Futures** with daily mark-to-market. Months and weeks were "Average Rate" futures that traded **until the last day of the delivery period**. Quarters and years cascaded.
- **DS (Deferred Settlement) Futures** for Month/Quarter/Year. Their **month expired on the last bank day *before* delivery**, so they did not trade during delivery [S5 §1.15]. DS futures were delisted and not migrated.

**EEX:** "EEX Nordic System Price Week/Month/Quarter/Year Futures". The current spec lists no days [S8 §1.1.6.2]. The EEX sales deck mentions the current week + 4, current month + 6, 7 quarters and 10 years [S7].

### A2. EPADs (Electricity Price Area Differentials)

**Definition (all venues):** EPAD = **area price − Nordic System Price**, in EUR/MWh. It can be positive, negative or zero [S1][S5]. The final settlement is the average over the delivery period of (area spot − system spot).

**Euronext (current [S1]):** **Month, Quarter and Year only, base only.** Day and week are "N/A" for every area.

| Code | Area | Bidding zone | Months | Quarters | Years |
|---|---|---|---|---|---|
| OS | Oslo | NO1 | 4 | 4 | 5 |
| KR | Kristiansand | NO2 | 4 | 4 | 5 |
| TH | Trondheim | NO3 | 4 | 4 | 5 |
| TR | Tromsø | NO4 | 4 | 4 | 5 |
| BE | Bergen | NO5 | 4 | 4 | 5 |
| LL | Luleå | SE1 | 4 | 4 | 5 |
| SU | Sundsvall | SE2 | 4 | 4 | 5 |
| ST | Stockholm | SE3 | 4 | 4 | 5 |
| MA | Malmö | SE4 | 4 | 4 | 5 |
| HL | Helsinki | FI | 4 | 4 | 5 |
| AR | Aarhus | DK1 | 4 | 4 | 5 |
| CP | Copenhagen | DK2 | 4 | 4 | 5 |
| VI | Vilnius | LT | 4 | 4 | 3 |

Code patterns: `[AA]BY-[YY]`, `[AA]BQ[Q]-[YY]` and `[AA]BM[MMM]-[YY]`. The March 2025 draft used a `SY` prefix [S3]. EPAD Vilnius was listed from 16 March 2026 [S2].

Timing rules:
- **EPAD Year:** expires on the 3rd bank day before delivery and cascades into quarters. Nordic areas list from the 5th year before delivery, Lithuania from the 3rd.
- **EPAD Quarter:** expires on the last bank day before delivery and cascades into months. Listing starts 10 months before delivery.
- **EPAD Month:** expires on the **last day of the delivery period**, so it trades during delivery. Listing starts 3 months before delivery.

**Not on Euronext:** **Tallinn (EE) and Riga (LV) EPADs.** Nasdaq had them; Euronext's current spec lists only Vilnius as a Baltic EPAD [S1][S5]. Nasdaq also had **EPAD weeks** (6 series) for the **Swedish and Finnish areas** [S5][S13]. Euronext does not list them.

**Nasdaq historical quotation (2020 and 2026 specs):**
- **Norwegian, Danish, Estonian and Latvian EPADs:** Month 3 / Quarter 3 / Year 3. The 2020 spec shows Latvia with 2 years.
- **Swedish and Finnish EPADs:** Week 6 / Month 3 / Quarter 3 / Year 4.

The Nasdaq EPAD Month and Week were "Average Rate" futures that traded until the end of the delivery period [S5].

**EEX alternative:** Nordic **zonal futures** (outright area price) [S7b][S8]:
- NO1, NO2, SE2, SE3, SE4: Week/Month/Quarter/Year
- NO3, NO4, NO5, SE1, FI: Month/Quarter/Year
- DK1, DK2: Day/Weekend/Week/Month/Quarter/Year

An EPAD equivalent can be derived as zonal minus SYS. These settle against the EPEX SPOT day-ahead price for the area.

### A3. Nordic peak-load contracts

- **None exist today** on Euronext [S1], on EEX [S8] (only Base is listed for Nordic SYS and zonal), or at the end of Nasdaq [S5].
- **Historical:** Nasdaq Commodities delisted the Nordic Electricity **Peak** Year, Quarter and Month DS Futures and the Peak Week Future in its notice **no. 74/15, effective 16 September 2015** [S12]. This comes from the notice title and search snippet. The page itself was blocked (HTTP 403), so the full text is unverified. The Nasdaq 2020 quotation list already shows Nordic Base only [S13].
- **Conclusion for the app:** Nordic = **base only**. For Nordic areas, "peak" can only be an analytical construct the user defines on spot data. No futures price exists to compare it against (post-2015).

### A4. Delivery hours, time zone, DST, settlement reference and the 15-min MTU

- **Delivery hours:** "Covering all hours of all days in the Delivery Period (00:00 – 24:00 CET)" [S1]. "CET" here means local Central European time, CET/CEST. The specs state that a base day "normally spans 24 hours. On changes to or from Daylight Saving Time affected Series will be one hour shorter or longer than normal" [S1 §2.4, §2.5]. Weeks normally have 168 h, months 672–745 h, quarters 2,159–2,209 h, and years 8,760/8,784 h.
- **Reference price:**
  - SYS: the **Nordic System Price** published by Nord Pool AS.
  - EPAD: the **SDAC Nordic Bidding Zone (Area) Price minus the Nordic System Price**, both published by Nord Pool [S1].
- **Final settlement (EDSP):** determined on the Expiration Day, or the first bank day after it if that is not a bank day.
  - **SYS:** "the average of the applicable Nordic System Price (96 15 minutes Spot Prices) on each day published in the Delivery Period" [S9, dated 22 June 2026].
  - **EPAD:** the same average applied to (area price − system price) [S9].
  - **Nasdaq (historical):** the "time weighted average of the applicable Spot Reference Fixes" [S14].
- **15-minute MTU:** SDAC went live with 15-minute MTU on **trading day 30 Sept 2025 for delivery day 1 Oct 2025** [S10]. Nord Pool publishes official prices and the system price at 15-min resolution, and also provides 30/60-min index endpoints [S10]. The Euronext specs (Nov 2026) define the underlying as the "Nordic System Price of each 15-minute Market Time Unit (MTU)" [S1].
  - **Effect on contract value:** none conceptually. The delivery-period average of 15-min prices equals the average of hourly averages when every hour has four quarter-hours.
  - **Implementation rule:** use 15-min series from 1 Oct 2025 delivery and hourly series before. This matches the user's rule.

### A5. Cascading, last trading day, trading during delivery

| Tenor | Trades during its own delivery? | Rule (Euronext, current) |
|---|---|---|
| Year | **No** | Expires 3rd bank day (Norway) before delivery and cascades into 4 quarters at the year's daily settlement price |
| Quarter | **No** | Expires last bank day before delivery and cascades into 3 months |
| Month (SYS & EPAD) | **Yes, whole month** | Expiration Day = last day of the delivery period. If that is a business day, orders close at 12:00 CET/CEST |
| Week (SYS) | **Yes** | Expiration Day = last day of the delivery period (Sunday). Effective trading ends on the last Norwegian bank day of the week (inference) |
| Day (SYS) | **No** | Expires last bank day before the delivery day (12:00 CET/CEST) |

**Historical caveat (Nasdaq):** the "Average Rate" month and week futures traded during delivery, but the **DS month futures expired before delivery** [S5]. A historical "month closing price" series may therefore have prices inside the delivery month for some products or periods and not for others. This is consistent with the user's observation that it "looks potentially a bit mixed". **The app must handle both cases.**

---

## B. Germany (EEX, Phelix-DE)

### B1. Contracts that exist (EEX German Power Futures, financial; spec release 0106a, 20 Nov 2026 [S8])

| Profile | Day | Weekend | Week | Month | Quarter | Year |
|---|---|---|---|---|---|---|
| **Base** (00–24) | yes | yes | yes | yes | yes | yes |
| **Peak** (08–20) | yes | yes | yes | yes | yes | yes |

Other German products exist and are **out of scope** unless wanted:
- Base Weekend Block Month/Quarter/Year
- 6-22 Block (Extended Peak) Week/Month/Quarter/Year
- 12-16 (Solar) Block Weekend/Week/Month/Quarter/Year
- 12-16 Weekend Block Month/Quarter/Year
- TB2 (top-to-bottom spread) Month/Quarter/Year

**No German off-peak future is listed** in the current spec. Off-peak can only be derived from base and peak (see B2).

**Maximum tradable maturities [S8 §1.1.8.1]:**
- Days: the next 34
- Weekends: the next 5
- Weeks: the current week + the next 4
- German Base Months: the current + the next 24
- German Peak Months: the current + the next 9
- Quarters: the next 11
- Years: the next 10

**Product history:** Phelix-DE futures launched in April 2017. The DE-AT-LU bidding zone split took effect on **1 Oct 2018**. Phelix-DE/AT Day, Weekend and Week futures were delisted on 24 Sept 2018 [S11]. Before Oct 2018, the German reference was the joint DE/AT price. This matters for history going back to 2012.

### B2. Exact peak definition (testable)

- **Contract spec [S8 §1.1.3]:** "times in this section correspond to the **local time** of the respective market area". Peak = "**08:00 until 20:00** for all Peak Delivery Days".
  - Peak Delivery Days are "**all days Monday through Friday** for EEX Power Peak Day/Week/Month/Quarter/Season/Year Futures".
  - They are also "Saturday and Sunday for EEX Power Peak Day/Weekend Futures".
- **Public holidays:** for German (and all non-Japanese) peak contracts, **no holiday exclusion exists**. Only EEX Japanese Peak has a clause that removes national holidays. **A German public holiday falling Mon–Fri is a peak day.** Secondary venues confirm the same treatment for their German peak products: CME "a weekday public holiday still counts", ICE "regardless of public holidays" [search snippets, secondary].
- **Index [S7 benchmark statement 020a, 2 Sep 2026]:** "Arithmetic mean of all auction prices of traded day-ahead contracts … for the **quarter hours between 08:00 – 20:00 (CE(S)T)**":
  - Peak Week: Monday to Friday of the week
  - Peak Month: "all days (Monday to Friday) of the respective month"
  - Peak Day: "the respective day (Monday to Sunday)", which allows weekend peak days
  - Peak Weekend: Saturday to Sunday
- **Off-peak:** no listed contract. A common analytical definition is the complement of peak within base: Mon–Fri 00–08 and 20–24, plus all of Saturday and Sunday. This is a **convention, not an EEX contract**.

### B3. DST, settlement reference, 15-min MTU

- **DST:** a base day has 24 MWh, or 23/25 MWh on the switch days [S8 §1.1.7]. Peak hours 08–20 local never contain the 02:00/03:00 transition, so **a peak day always has 12 h (48 quarter-hours)**.
- **Final settlement [S8 §D 2.2.1.2]:** an index equal to "the mean value of all auction prices of the Day-Ahead contracts traded for the respective market area and delivery time (Base/Peak/Block) of the respective delivery period". For Germany this is **Phelix-DE**, computed by EEX from the **EPEX SPOT** day-ahead (SDAC) auction for the DE-LU area. Phelix-DE is EEX's only "significant" benchmark under the EU BMR [S7].
- **15-min MTU:** since SDAC 15-min go-live (delivery 1 Oct 2025), the benchmarks are based on **quarter-hourly** contracts. GB, Serbia and Switzerland are the exceptions, still hourly [S7].
  - A month index is the plain arithmetic mean over all quarter-hours of the month (base) or over the peak quarter-hours.
  - This equals the hour-weighted average. Before Oct 2025 it was the mean of the hourly prices.
- **Final settlement price timing:** fixed on the Last Trading Day. If the delivery period ends on a Sunday, or on a public holiday that follows a Sunday, it is fixed on the first Exchange Day after the end of the delivery period. Cash settlement follows on t+1 [S8].

### B4. Cascading, last trading day, trading during delivery [S8 §C 1.1.2, §D 2.1]

| Tenor | Last Trading Day | Trades during delivery? |
|---|---|---|
| Day | The day of the spot auction for that delivery day (D-1), or the previous Exchange Day if D-1 is not one | No |
| Weekend | The Friday before the weekend | No |
| Base Week | **Friday of the delivery week** | **Yes (Mon–Fri)** |
| Peak Week | The Exchange Day before the last peak delivery day, usually Thursday | **Yes (Mon–Thu)** |
| Month | The day of the spot auction for the **last delivery day** of the month | **Yes, almost the whole month** |
| Quarter / Year | 3rd exchange (ECC business) day before delivery start | No (cascades) |

**Cascading (different from the Nordics):**
- **Year → the 3 months Jan, Feb, Mar + quarters Q2, Q3, Q4.** It does **not** cascade into four quarters.
- Quarter → its 3 months.
- Both happen on the 3rd ECC business day before delivery.

---

## C. Week numbering and day contracts vs weekends/holidays

- **Weeks:** all venues define the week as **Monday–Sunday**. Euronext: "The applicable calendar week (Monday – Sunday)", designated by a two-digit week number plus a two-digit year [S1]. EEX: Base Week benchmark = "the respective week (Monday to Sunday)" [S7].
  - None of the documents read **explicitly cites ISO 8601**. The Mon–Sun definition and the Nordic/German calendar convention (ISO 8601 = DIN 1355/EN 28601, used for week numbers in NO/SE/FI/DK/DE) make ISO week numbering the near-certain convention. **Edge cases are unverified:** week 53 (2026 has an ISO week 53, 28 Dec 2026 – 3 Jan 2027) and which `[YY]` is used for a week spanning New Year.
- **Day contracts:**
  - **Nordic (Euronext SYS days):** 9 rolling series, first traded 9 calendar days before delivery. This implies a contract for **every calendar day, including Saturdays, Sundays and holidays**. Nasdaq's migration FAQ confirms day futures for Saturday/Sunday delivery existed [S6]. Expiry is the last Norwegian bank day before the delivery day, so weekend and Monday days all stop trading on the preceding bank day.
  - **Germany (EEX):** Day futures cover every calendar day (next 34 days). A separate **Weekend** future covers Sat+Sun. **Peak Day** futures exist for weekend days too, covering 08–20 that day. Holidays are not excluded.

---

## Implications for the app

**Contract universe per market (what to request from Volue; expect gaps, see §6):**

| Market | Base | Peak | Notes |
|---|---|---|---|
| Nordic SYS ("np") | D, W, M, Q, Y | — | Nasdaq until 13 Mar 2026, then Euronext; EEX has W/M/Q/Y |
| Nordic EPADs | M, Q, Y | — | NO1–5, SE1–4, FI, DK1, DK2 (+LT since Mar 2026). EE/LV only historically (Nasdaq). SE/FI EPAD weeks only historically |
| Area price (realised) for an EPAD area | = SYS + EPAD | — | The app should compute the "area forward" as SYS + EPAD for the same tenor |
| Germany (Phelix-DE) | D, WE, W, M, Q, Y | D, WE, W, M, Q, Y | Off-peak: derived only. Pre-Oct-2018 history is DE/AT |

**Peak hour rule (DE), as a testable statement:**
> A delivery quarter-hour `t` (local time Europe/Berlin) belongs to German Peak if and only if `weekday(t) ∈ {Mon, Tue, Wed, Thu, Fri}` and `08:00 ≤ localtime(t) < 20:00`. Public holidays are **not** excluded. Each peak day has exactly 12 h / 48 QH regardless of DST.
>
> The Peak Week, Month, Quarter and Year realisation is the arithmetic mean of the day-ahead prices over all such quarter-hours (hours before 1 Oct 2025) in the delivery period. Peak Day and Peak Weekend contracts for Sat/Sun use 08:00–20:00 on those days.

Test cases:
- 2026-12-25 (Friday, Christmas Day) is peak.
- 2026-03-29 (Sunday, DST start) has no Mon–Fri peak. The Base day has 23 h.
- 2026-10-26 (Monday after DST end) is a normal 12-h peak day.

**DST rule (both markets):** delivery days run 00:00–24:00 **local** (Europe/Oslo, Europe/Berlin, which are the same CET/CEST rules). A base day has 23 h (92 QH) on the last Sunday of March and 25 h (100 QH) on the last Sunday of October. Realised averages must be computed over the actual MTUs, never over a fixed 24 × days. Store timestamps in UTC and derive local delivery days.

**Realisation averaging:**
- The realised price for any contract is the **simple mean of all MTU prices in its delivery hours**. Use 15-min MTUs from delivery 1 Oct 2025 and hourly before.
- EPAD realisation = mean(area) − mean(SYS) over the same MTUs.
- Euronext's wording "average of … 96 15-minute spot prices on each day" leaves it ambiguous whether this is a mean over all MTUs or a mean of daily means. The difference arises only on DST days and is negligible, but pick one and document it. Recommendation: mean over all MTUs, which matches the Nasdaq "time-weighted" and EEX wording.

**Trading-during-delivery behaviour (what closing-price series can contain):**
- **Months (Nordic SYS/EPAD on Euronext and Nasdaq "average rate"; German months):** prices **may continue inside the delivery month** until expiry. Nasdaq **DS** months stopped before delivery, and Volue history may mix the two. The app must accept either and never assume one.
- **Weeks:** trade during delivery. DE Base until Friday, DE Peak until about Thursday, Nordic until the last bank day of the week.
- **Days, quarters and years:** never trade during their own delivery. Quarters and years cascade.
- **"Last available price before delivery"** = the last close on or before the last trading day prior to delivery start. This is a well-defined rule for every tenor.

---

## Confidence / unverified

**High confidence (read in primary documents):**
- Euronext Nordic contract suite, codes, expiries, cascading, CET 00–24, DST hours, 15-min underlying and EDSP method [S1][S9]
- Nasdaq final quotation list and product families, including DS vs average-rate [S5]
- Migration dates [S2][S4][S6]
- EEX German product list, peak definition (local 08–20, Mon–Fri, no holiday exclusion except Japan), DST, last trading days, Year → 3M + 3Q cascade, quarter-hour benchmark methodology [S7][S8]
- SDAC 15-min go-live 1 Oct 2025 [S10]

**Medium / secondary:**
- The 2015 Nasdaq Nordic peak delisting date (16 Sep 2015). It rests on the GlobeNewswire notice title and snippet; the page returned HTTP 403 [S12]. It is consistent with the 2020 list showing base only.
- EEX Nordic offering details come from a sales deck [S7b] plus the spec list [S8]. The deck's text on the Nordic SYS final settlement mentions "EPEX" (likely a template artefact), but the benchmark statement says the Nordic Power index is based on Nord Pool's system price [S7].

**Unverified (no explicit primary statement found):**
1. **ISO 8601 week numbering** in Euronext/EEX contract names, plus week-53 and year-boundary handling. Recommended handling: assume ISO and validate against the Volue series names and delivery dates.
2. **Whether Volue's monthly `clo` series contain in-delivery prices**, and for which periods (DS vs average-rate products on Nasdaq). Must be checked empirically per series.
3. **Volue naming after the venue change** (do `nasdaq` series continue after 13 Mar 2026, or are there `euronext` series?). Check in Volue.
4. When Nasdaq introduced the "Average Rate" (in-delivery) month futures, and whether historical EPAD months (earlier called CfDs) were DS-type. Not established.
5. Exact Euronext EDSP aggregation on DST days (mean of all MTUs vs mean of daily means). Immaterial in size.
6. Historical German **off-peak** futures: none in the current spec; any historical listing was not researched.
7. Euronext SYS Day contracts for weekend days: inferred from "9 series" and "first trading 9 calendar days before". Nasdaq evidence confirms weekend-day contracts existed there.

---

## Sources

| ID | Source | Version / date | URL |
|---|---|---|---|
| S1 | Euronext – Contract Specifications, Power Derivatives, Nordic and Baltic (EPAD) Power Futures Contracts | 2 Nov 2026 (current; linked from Euronext EPAD spec page, page last updated 14 Aug 2025) | https://live.euronext.com/sites/default/files/documentation/contract-specifications/20261102%20Euronext-Nord%20Pool%20-%20Power%20Derivatives%20Contract%20Specifications.pdf |
| S2 | Euronext – same document, earlier version (quotation list with Vilnius start date 16 Mar 2026) | 29 Aug 2025 | https://connect2.euronext.com/sites/default/files/it-documentation/29-august-2025-contract-specifications-nordics-and-baltic-epad-power-derivatives.pdf |
| S3 | Euronext/Nord Pool – Power Derivatives Contract Specifications (draft, `SY` code prefix) | 18 Mar 2025 | https://www.nordpoolgroup.com/499b7d/globalassets/download-center/power-futures/power-derivatives---contract-specifications.pdf |
| S3b | Nord Pool – Euronext Nord Pool Power Futures market page (migration complete 14 Mar 2026, full suite from 16 Mar 2026) | accessed 2026-12-15 | https://nordpoolgroup.com/en/trading/euronext-nord-pool-power-futures-market/ |
| S4 | Nasdaq – Commodities migration page / search summary (service withdrawal 30 Jun 2026) | accessed 2026-12-15 (page timed out; via search result) | https://www.nasdaq.com/solutions/commodities-migration |
| S5 | Nasdaq Oslo / Nasdaq Clearing – Trading/Clearing Appendix 2, Contract Specifications ("All products delisted effective 30 April 2026") | effective 30 Apr 2026 (doc dated 2026-03-31) | https://www.nasdaq.com/docs/2026/03/31/2026-03-31_Joint_Appendix_2_Contract_Specification.pdf |
| S6 | Nasdaq – Migration to Euronext webinar slides (in/out-of-scope products, migration weekend 13–15 Mar 2026, FAQ) | 17 Feb 2026 | https://nasdaq.com/docs/2026/02/26/Webinar%20slides%20February%2017.pdf |
| S7 | EEX – Benchmark Statements, Release 20a (Phelix-DE and other power benchmark methodologies) | 2 Sep 2026 | https://www.eex.com/fileadmin/EEX/Downloads/Trading/Benchmark/20260902_Benchmark_Statements_020a.pdf |
| S7b | EEX – "Trading Nordic Power on the European Energy Exchange" (sales presentation) | 3 Nov 2026 | https://www.eex.com/fileadmin/EEX/Markets/Power_Derivates_Market/Power_Nordics/2026-11-03_Nordic_Power_Presentation.pdf |
| S8 | EEX – Contract Specifications, Release 0106a (English for information; German version legally binding) | 20 Nov 2026 | https://www.eex.com/fileadmin/EEX/Downloads/Rules/Contract_Specifications/20261120_EEX_Contract_Spezifications_0106a_E_FINAL.pdf |
| S9 | Euronext Nord Pool & Euronext Amsterdam – Daily and Exchange Delivery Settlement Price Procedures, Nordic Power Futures | 22 Jun 2026 | https://live.euronext.com/sites/default/files/documentation/contract-specifications/Power%20Futures%20Daily%20Settlement%20Price%20Procedures.pdf |
| S10 | SDAC/Market Coupling Steering Committee – go-live of 15-min MTU (trading day 30 Sep 2025, delivery 1 Oct 2025); Nord Pool 15-min MTU FAQ | Sep 2025 | https://bsp-southpool.com/sites/default/files/media/file/2025/11/market-coupling-steering-committee-confirms-go-live-of-15-minute-mtu-in-sdac-on-trading-day-30-september-2025-for-delivery-day-1-october-2025.cleaned.pdf ; https://www.nordpoolgroup.com/en/trading/transition-to-15-minute-market-time-unit-mtu/ |
| S11 | EEX / EPEX customer information on the DE-AT bidding-zone split (1 Oct 2018) and Phelix-DE/AT delisting | 2017–2018 | https://www.epexspot.com/sites/default/files/download_center_files/181001_EPEXSPOT_Press_Release_Split-DE-AT.pdf ; https://www.eex.com/fileadmin/Global/News/EEX/EEX_Customer_Information/2018/20180921_Customer_Information_-_Change_Phelix_Settlement.pdf |
| S12 | Nasdaq Commodities notice no. 74/15 "Delisting of Contracts September 16, 2015" (secondary: title/snippet only, page 403) | 4 Sep 2015 | https://www.globenewswire.com/news-release/2015/09/04/766211/0/en/no-74-15-Delisting-of-Contracts-September-16-2015.html |
| S13 | Nasdaq – Appendix 2 Contract Specifications (track changes), quotation list | effective 23 Nov 2020 | https://nasdaq.com/docs/2020/10/26/2020-11-23-Joint-Appendix-2-Contract-specification-track-changes.pdf |
| S14 | Nasdaq – Appendix 2 Contract Specifications (track changes), EDSP "time weighted average" | effective 1 Oct 2025 | https://www.nasdaq.com/docs/2025/09/26/2025-10-01_Joint_Appendix_2_Contract_Specification_track%20changes%20%281%29.pdf |
