# Research: UK (Great Britain) power futures contract rules

**Purpose:** input to the PRD. Covers the UK contract set, the EFA calendar, delivery hours, time zones and DST, the settlement reference, and cascading, so that the app can compare EEX GB closing prices (served by Volue) with CET-labelled EUR forecasts.
**Researched:** 2026-12-15
**Method:** primary documents were downloaded and read in full where possible: EEX contract specifications (current and historical releases), the EEX Benchmark Statement, EEX's contract-details file, ICE Futures Europe Contract Rules Section W, the ICE EFA Calendar, the EPEX SPOT index description, NESO documents, and UK and ECB pages. Secondary sources are marked as such. Source IDs [U1]–[U18] are listed at the end.

---

## 0. Headline finding (read this first)

**EEX GB Power Futures do not use EFA months.** They mix two conventions:

- **Delivery days are EFA days.** An EFA day runs 23:00 to 23:00 UK local time, which is 00:00 to 24:00 CE(S)T. Peak hours are the EFA peak, 07:00–19:00 UK, which is 08:00–20:00 CE(S)T.
- **Months, quarters, seasons and years are Gregorian**, counted in those EFA/CET days. For example, EEX GB Base Jan-2027 covers delivery days 1–31 Jan 2027 (744 h). It is not EFA Jan-2027, which covers 4–31 Jan 2027 (672 h).
- **Weeks are ISO 8601 weeks (Monday–Sunday).** These are identical to EFA week numbers.

Evidence: [U1] §1.1.5, [U3] (delivery dates and hour counts per listed contract), and [U2] (settlement index hours in CE(S)T). The ICE EFA calendar [U6], read with ICE Rules W.3 [U5], is only needed if the app ever ingests ICE or OTC EFA-month data. The Volue UK series are stated to come from EEX, so **for the Volue/EEX data the app needs Gregorian periods with CET-day boundaries, not EFA months.** This should still be checked against the Volue series metadata (see §9).

Because the UK and the EU change clocks at the same instant (01:00 UTC), UK local time is **always exactly CE(S)T − 1 h**. As a result, **an EFA day equals a CET calendar day**, including on the 23 h and 25 h days. This makes alignment with CET-labelled forecasts simple (§4).

---

## 1. The EFA calendar (Q1)

### 1.1 Definition

| Element | Rule | Source |
|---|---|---|
| EFA day | Runs from 23:00 UK local time on day D−1 to 23:00 on day D, and is named after day D, the day on which it ends. It is 23 h on the March clock-change day and 25 h on the October one. | ICE Rules W.3 "Delivery Day" (Base: "beginning at 23:00 hours … ending at 23:00 hours on the following day (irrespective of whether this encompasses 23, 24 or 25 sequential hours)") [U5]. NESO DC glossary: "the period commencing 23.00 hours on any Day and ending 23.00 hours on the next following Day … deemed to correspond to the EFA Day when it is the Day on which the EFA Day ends" [U10]. EPEX: "EFA days; spanning from 23h00 to 23h00 local UK time, corresponding to 0h00 to 24h00 CET" [U8]. |
| EFA week | Runs Monday to Sunday (EFA days). **EFA week numbers equal ISO 8601 week numbers**, and week 1 is the ISO week 1. | I parsed the ICE EFA Calendar 2011–2019 [U6]. For every year I could parse (2011–2015 and 2017–2019), the first EFA week starts on the Monday of ISO week 1 (e.g. 2013 starts Mon 31 Dec 2012, 2016 starts Mon 4 Jan 2016). 2015 has 53 weeks, as ISO 2015 does. |
| EFA year | The ISO year: 52 or 53 weeks. 53-week years in 2000–2040 are 2004, 2009, 2015, **2020, 2026**, 2032 and 2037. | Derived from [U6] and ISO 8601. ICE names the exceptions "December 2004 and every December thereafter where the numbering of weeks under the EFA Calendar results in a sixth week" [U5]. |
| EFA month | Follows a **4-4-5** week pattern. Jan, Feb, Apr, May, Jul, Aug, Oct and Nov have 4 weeks (28 days). Mar, Jun, Sep and Dec have 5 weeks (35 days). **December has 6 weeks (42 days) in 53-week years.** Week ranges: Jan W1–4, Feb W5–8, Mar W9–13, Apr W14–17, May W18–21, Jun W22–26, Jul W27–30, Aug W31–34, Sep W35–39, Oct W40–43, Nov W44–47, Dec W48–52 (or W48–53). | ICE Rules W.3 "EFA Calendar" [U5] (28/35 days for base, 20/25 weekdays for peak, plus the sixth-week exception). The month headers of the ICE EFA Calendar are consistent with this [U6]. |
| EFA quarter | Three EFA months (4+4+5 weeks = 91 days). Q4 has 98 days in 53-week years. | ICE Rules W.3 [U5] |
| EFA season | **Summer = W14–W39** (EFA Apr–Sep, 26 weeks). **Winter = W40 of year y to W13 of year y+1** (EFA Oct–Mar, 26 weeks, or 27 when December has 6 weeks). | ICE Rules W.3 (a season "commences April, and October"; four 28-day and two 35-day months) [U5]. Wikipedia, citing the ICE EFA calendar: "winter (WK 40 – WK 13) and summer (WK 14 – WK 39)" [U14, secondary]. |
| EFA blocks | The six 4-hour blocks of an EFA day, in UK local time: **1 = 23:00–03:00, 2 = 03:00–07:00, 3 = 07:00–11:00, 4 = 11:00–15:00, 5 = 15:00–19:00, 6 = 19:00–23:00.** In CE(S)T they are 00–04, 04–08, 08–12, 12–16, 16–20 and 20–24. Clock changes happen inside block 1, which is therefore 3 h in March and 5 h in October. | NESO: "EFA Block … a four-hourly electricity forward agreement period falling in an EFA Day, save that any such period spanning across the March or October clock-change days shall be one hour shorter … or one hour longer" [U10]. NESO example: EFA 1 for EFA date 01/02/2022 runs from 31/01/2022 23:00 to 01/02/2022 03:00 [U11]. The 4-hour spacing starting at 23:00 gives the rest. |
| EFA peak | Blocks 3–5 (07:00–19:00 UK) on Monday–Friday, **including bank holidays.** Off-peak is everything else. | ICE peak month = 20 weekdays in a 4-week month and 25 in a 5-week month, i.e. all weekdays [U5]. Wikipedia: peak exists for "WD3, WD4, and WD5 (also on bank holidays)" [U14, secondary]. EEX GB peak contracts include bank holidays too (§3). |

### 1.2 Worked examples (computed with the rules above; times are period start → period end, end exclusive)

| Period | EFA days (first..last) | UK local | CE(S)T | Hours |
|---|---|---|---|---|
| **EFA Jan-2027** | Mon 4 Jan 2027 .. Sun 31 Jan 2027 (28 d, 20 weekdays) | 3 Jan 23:00 GMT → 31 Jan 23:00 GMT | 4 Jan 00:00 → 1 Feb 00:00 | 672 |
| **EFA Mar-2027** | 1 Mar .. 4 Apr 2027 (35 d) | 28 Feb 23:00 GMT → 4 Apr 23:00 BST | 1 Mar 00:00 CET → 5 Apr 00:00 CEST | 839 (includes DST day 28 Mar) |
| **EFA Q1-2027** | 4 Jan .. 4 Apr 2027 (91 d, 65 weekdays) | 3 Jan 23:00 GMT → 4 Apr 23:00 BST | 4 Jan 00:00 → 5 Apr 00:00 | 2183 |
| **EFA Dec-2026** (6 weeks, because 2026 has ISO W53) | 23 Nov 2026 .. 3 Jan 2027 (42 d) | 22 Nov 23:00 → 3 Jan 23:00 | 23 Nov 00:00 → 4 Jan 00:00 | 1008 |
| **EFA Winter-2026** (Oct-26..Mar-27) | 28 Sep 2026 .. 4 Apr 2027 (189 d = 27 weeks) | 27 Sep 23:00 BST → 4 Apr 23:00 BST | 28 Sep 00:00 CEST → 5 Apr 00:00 CEST | 4536 |
| **EFA Summer-2027** | 5 Apr .. 3 Oct 2027 (182 d) | 4 Apr 23:00 BST → 3 Oct 23:00 BST | 5 Apr 00:00 → 4 Oct 00:00 | 4368 |

All EFA months for 2026: Jan 29 Dec 2025–25 Jan; Feb 26 Jan–22 Feb; Mar 23 Feb–29 Mar; Apr 30 Mar–26 Apr; May 27 Apr–24 May; Jun 25 May–28 Jun; Jul 29 Jun–26 Jul; Aug 27 Jul–23 Aug; Sep 24 Aug–27 Sep; Oct 28 Sep–25 Oct; Nov 26 Oct–22 Nov; Dec 23 Nov 2026–3 Jan 2027.
All EFA months for 2027: Jan 4–31 Jan; Feb 1–28 Feb; Mar 1 Mar–4 Apr; Apr 5 Apr–2 May; May 3–30 May; Jun 31 May–4 Jul; Jul 5 Jul–1 Aug; Aug 2–29 Aug; Sep 30 Aug–3 Oct; Oct 4–31 Oct; Nov 1–28 Nov; Dec 29 Nov 2027–2 Jan 2028.

For contrast, the **EEX (Gregorian) equivalents** are confirmed by EEX's contract-details file [U3]:

| EEX contract | Delivery days | CE(S)T | Base hours | Peak days |
|---|---|---|---|---|
| GB Base/Peak Month Jan-2027 | 1–31 Jan 2027 | 1 Jan 00:00 → 1 Feb 00:00 | 744 | 21 (1 Jan, New Year's Day, included) |
| GB Month Mar-2026 | 1–31 Mar 2026 | — | 743 (DST) | 22 |
| GB Month Oct-2026 | 1–31 Oct 2026 | — | 745 (DST) | 22 |
| GB Month Dec-2026 | 1–31 Dec 2026 | — | 744 | **23 (25 and 28 Dec bank holidays included)** |
| GB Quarter Q1-2027 | 1 Jan–31 Mar 2027 | 1 Jan 00:00 → 1 Apr 00:00 | 2159 | 64 |
| GB Season Win-2026 | 1 Oct 2026–31 Mar 2027 | | 4368 | 130 |
| GB Season Sum-2027 | 1 Apr–30 Sep 2027 | | 4392 | 131 |
| GB Year Cal-2027 | 1 Jan–31 Dec 2027 | | 8760 | 261 |
| GB Base Week 2026-W53 | Mon 28 Dec 2026–Sun 3 Jan 2027 | | 168 | — |
| GB Peak Week 2026-W53 | Mon 28 Dec 2026–Fri 1 Jan 2027 | | — | 5 (bank holidays 28 Dec and 1 Jan included) |

---

## 2. Which UK power futures exist (Q2)

### 2.1 EEX (financially settled, cash-settled in GBP), spec release 0106a, 20 Nov 2026 [U1]

- **Listed set** (§A 1.1.6.2): "EEX GB Power **Base Day/Weekend/Week/Month/Quarter/Season/Year** Futures" and "EEX GB Power **Peak Week/Month/Quarter/Season/Year** Futures". There is also an EEX GB TB2 Power Month/Quarter/Year Future (a spread product, out of scope). **There is no GB Peak Day or Peak Weekend future.** This matches what Volue offers: daily contracts are base only, weekly contracts are base and peak.
- **Calendar:** Gregorian. §1.1.5: "A Season comprises either October through March (Winter Season) or … April through September (Summer Season)"; "A Year corresponds to the time from 1 January to 31 December of a calendar year." The contract-details file [U3] gives first and last delivery dates on Gregorian month boundaries for every listed GB month, quarter, season and year (§1.2 table). **EEX lists calendar years** as well as seasons.
- **Maturities actually listed** on 10 Dec 2026 [U3]: about 10 days ahead (day futures), 2 weekends, the current week plus 4 more, the current month plus the next 3, the next 4 quarters, the next 4 seasons, and the next 2 years. This matches the EEX product page: "next 11 days and the next 2 weekends, the current and the next 4 weeks … the current and the next 3 months, 4 quarters, 4 seasons and 2 years" [U4]. The spec gives the *maximum*: day 34, weekend 5, week current+4, month current+6, quarter 7, season 6, year 10 (§1.1.8.1). The exact number is set by the Management Board.
- Product codes (EEX): base day FU01–FU31 (by day of month), weekend FUW*, base week FUB1–5, peak week FUP1–5, base month FUBM, peak month FUPM, base quarter FUBQ, peak quarter FUPQ, base season FUBS, peak season FUPS, base year FUBY, peak year FUPY [U3, U17].
- Pricing: "GBP per MWh to the second decimal place (EEX GB Power Futures)", tick GBP 0.01/MWh (§B 2) [U1]. EEX trading hours for GB are 08:00–18:00 CET [U4].

### 2.2 ICE (for comparison): ICE Futures Europe, not ICE Endex

- UK power at ICE is listed by **ICE Futures Europe** (London). I found no UK power product on ICE Endex. These contracts are **physically delivered** by Energy Contract Volume Notifications (ECVNs) into BSC energy accounts, and are not cash-settled [U5].
- ICE Contract Rules Section W define four contracts: "UK Base Electricity Futures Contract (EFA)", "UK Peak … (EFA)", "UK Base … (Gregorian)" and "UK Peak … (Gregorian)" [U5]. Monthly groupings "may, at the discretion of the Exchange, be based on … the EFA Calendar or Gregorian Calendar" (W.1(c)).
- The current ICE product pages are the **Gregorian** versions: UK Base Electricity Future (Gregorian), symbol UBL, "23:00 – 22:59 LLT Monday – Sunday" [U7a]; UK Peak Electricity Future (Gregorian), symbol UPL, "07:00 - 19:00 LLT Monday - Friday", contract size = 1 MW × weekdays × 12 h [U7b]. Both list "up to 156 consecutive month contracts", with quarters, seasons and calendars as strips of months. Last trading: "17:00 LLT two Business Days prior to the start of the delivery period". LLT = London local time.
- I could not confirm whether ICE still lists EFA-month products (see §10). Historically, the UK OTC and broker market traded EFA months, quarters and seasons, which is why "EFA" appears so often in UK power material.

---

## 3. Peak and base definitions (Q3)

**Base (EEX GB):** all hours of every delivery day, 00:00–24:00 CE(S)T, which is 23:00 (previous day) to 23:00 UK local. That is 24 h, 23 h on the last Sunday of March, and 25 h on the last Sunday of October.

**Peak (EEX GB):** 08:00–20:00 CE(S)T = **07:00–19:00 UK local** (EFA blocks 3–5), **every Monday–Friday, including UK bank holidays.** That is 12 h per peak day. DST never affects peak hours, because clock changes happen on Sundays inside EFA block 1.

Evidence and a documented inconsistency:
- The **EEX Benchmark Statement 020a** (2 Sep 2026) [U2] defines the indices that settle the futures. Base benchmarks use "auction prices … for the quarter hours between 00:00 - 24:00 (CE(S)T)". The Peak Week benchmark uses "between 08:00 - 20:00 (CE(S)T) and the respective week (Monday to Friday)", and the Peak Month benchmark uses "08:00 - 20:00 (CE(S)T) for all days (Monday to Friday) of the respective month". The **British Power Benchmarks are "based on hourly contracts"** from "EPEX SPOT SE for the market area Great Britain", in GBP/MWh. The GB benchmarks named are: Base Day, Base Weekend, Base Week, Base Month, Peak Week, Peak Month, and TB2 Month.
- The EPEX SPOT index description says the same thing in UK terms [U8]: GB daily indices are "based on EFA days; spanning from 23h00 to 23h00 local UK time, corresponding to 0h00 to 24h00 CET"; "MONTHLY GB PEAK: … between 8h00 CET (including) and 20h00 CET (excluding) for all weekdays (Monday to Friday)". There is no holiday exclusion.
- **Bank holidays are included.** EEX's contract-details file gives these peak delivery-day counts: Jan-2026 = 22 (includes 1 Jan), Dec-2026 = 23 (includes 25 and 28 Dec), and the Peak Week 2026-W01 = 29 Dec 2025–2 Jan 2026 with 5 days [U3]. These are all plain weekday counts.
- **Inconsistency:** since release 0093a (19 Dec 2024), EEX's contract specification §1.1.3 says "times in this section correspond to the local time of the respective market area" and defines Peak as "08:00 until 20:00" and Base as "00:00 until 24:00" [U1]. Read literally for GB, that would mean 08–20 *UK* time and midnight-to-midnight UK days. That contradicts the Benchmark Statement (CE(S)T), the EPEX GB index (EFA day) and the market convention. The settlement price comes from the benchmark index [U1 §D 2.2.1.2], so **07:00–19:00 UK / 08:00–20:00 CET is the operative definition.** The wording was most likely added for Japanese power (JST) and is generic. It is still unconfirmed with EEX (see §10).
- **No extended-peak or other shapes** are listed for GB at EEX (no 6-22, solar or Mon–Sun peak). The only other GB shape is TB2, which is out of scope. In the EFA/OTC world there are also off-peak and individual EFA-block products, which the app does not need.

---

## 4. Time zone and DST (Q4)

- **The clock-change rule is the same in the UK and the EU.** UK: "the clocks go forward 1 hour at 1am on the last Sunday in March, and back 1 hour at 2am on the last Sunday in October" [U12]. 1 am GMT and 2 am BST are both 01:00 UTC. EU: summer time begins and ends at 01:00 GMT/UTC on the last Sunday of March and October (Directive 2000/84/EC Arts 2–3) [U13]. Dates: 2026: 29 Mar and 25 Oct. 2027: 28 Mar and 31 Oct.
- So **UK local = CE(S)T − 1 h at every instant.** I checked this numerically around both 2026 changes with the IANA zones Europe/London and Europe/Berlin.
- **Mapping:** EFA day D = [D−1 23:00 UK, D 23:00 UK) = [D 00:00 CE(S)T, D+1 00:00 CE(S)T). The CET date is the EFA day name. In March the missing hour is 02:00–03:00 CET (01:00–02:00 UK), in EFA block 1. In October the repeated hour is 02:00–03:00 CEST/CET (01:00–02:00 BST/GMT), also in block 1.
- **Day lengths:** the EFA day on the last Sunday of March has 23 h and the one on the last Sunday of October has 25 h. These are the same dates as the CET 23 h and 25 h days. EEX confirms the contract sizes: Day 29 Mar 2026 = 23 MWh, Month Mar-2026 = 743 h, Month Oct-2026 = 745 h [U3]. The specification says the same: "24 MWh per Base Delivery Day, on the day of the switch from or to summer time it amounts to 25 MWh or 23 MWh" [U1 §1.1.7].
- **Half-hourly settlement:** the GB balancing market (BSC) uses 30-minute settlement periods ("a 30 minute period in the Delivery Day commencing on the hour or the half-hour" [U5]). That gives 48 per day, 46 and 50 on clock-change days. **The EEX futures reference is hourly**, not half-hourly (§5).

---

## 5. Settlement reference (Q5)

- **Final settlement:** the financial EEX power futures settle against "an index … which is the mean value of all auction prices of the Day-Ahead contracts traded for the respective market area and delivery time (Base/Peak/Block) of the respective delivery period" [U1 §D 2.2.1.2]. For GB this is the **EEX GB Power Base/Peak index, administered by EEX AG, computed from the EPEX SPOT GB hourly (60-min) day-ahead auction**, in **GBP/MWh** [U2]. It is a simple **arithmetic mean** over all hourly auction prices in the delivery period, not volume-weighted and not a mean of daily means [U2]. Settlement is in cash, T+1 [U1 §D 2.2.3.1]. Negative prices are allowed.
- The **EPEX GB 60-min day-ahead auction** has not been part of SDAC since Brexit (from 1 Jan 2021): "the GB Day-Ahead 60 min auction is no longer part of the European Single Day-ahead Coupling (SDAC)" [U9]. EPEX also runs a GB Day-Ahead 30-min auction at 15:30 GMT [U9], and Nord Pool runs the separate N2EX GB day-ahead auction. Both are **different prices and are not the EEX reference.**
- **History and changes:**
  - Release 0081b (9 Jan 2023) already said: "Great Britain: is based on the respective spot market index as determined by EPEX Spot … The indices of EPEX Spot are currently determined by EEX AG" [U16]. The 2023 text also defined the reference as "hourly Day-Ahead contracts".
  - Before 2021, the GB 60-min auction was coupled in the SDAC/MRC, and the gate-closure time moved after Brexit. A secondary search snippet citing an EPEX brochure says it moved from 11:00 GMT to 09:20, but I did not verify this in the primary document.
  - I found **no evidence that EEX GB futures ever settled against N2EX**, but I did not check releases older than 2023.
  - **Possible future change:** EEX footnote: "Until the introduction of 15-minute MTU in the market area Great Britain, the index for … TB2 GB … will be based on … 60-minute MTU" [U1]. If GB moves to a 15-minute day-ahead MTU, the GB benchmark will probably switch to quarter-hours, like the other areas. The arithmetic mean over a period is unchanged in substance.

---

## 6. Cascading, last trading day, trading during delivery (Q6), EEX [U1 §C 1.1.2, §D 2.1; dates from U3]

| Contract | Last trading day | Trades during own delivery? |
|---|---|---|
| Day | The day the spot auction for that delivery day is held. Weekend and Monday days roll back to the previous exchange day, e.g. Sun 29 Nov 2026 has LTD Fri 27 Nov. | No |
| Weekend | Friday before the weekend | No |
| Base Week | **"the Friday of the current delivery period"** (e.g. 2026-W53: delivery 28 Dec–3 Jan, LTD Wed 30 Dec 2026 because of the holidays) | **Yes** (Mon–Fri of the delivery week) |
| Peak Week | "the Exchange Day before the last Peak Delivery Day" (usually Thursday) | **Yes** |
| Month | "the day the spot market auction(s) for the last delivery day of the delivery period is/are conducted" (e.g. Jan-2027 LTD 29 Jan 2027) | **Yes**, almost all of the delivery month |
| Quarter / Season / Year | Third exchange day before delivery start (also the third ECC business day) | No, because they cascade first |

- **Cascading** happens on the third ECC business day before delivery:
  - **Year** becomes Jan, Feb and Mar months plus Q2, Q3 and Q4.
  - **Season** becomes three months plus the following quarter. Winter becomes Oct, Nov and Dec months plus Q1. Summer becomes Apr, May and Jun months plus Q3.
  - **Quarter** becomes its three months [U1 §D 2.1].
- **LTDs follow the EEX/ECC exchange-day calendar, not UK bank holidays.** For example, Q2-2027 has LTD Thu 25 Mar 2027 because Good Friday 26 Mar and Easter Monday 29 Mar 2027 are not exchange days [U3]. Final settlement prices are generally fixed on the LTD. Where the period ends on a Sunday or a holiday after a Sunday, they are fixed on the next exchange day [U1].
- **Consequence for Volue closes:** for the **current month and current week**, EEX keeps producing settlement prices during delivery, until the LTD. Whether Volue's "ca" (closing) series carry those in-delivery values has to be checked on the data, as for the other areas.

---

## 7. Week numbering (Q7)

- **ISO 8601** (Monday–Sunday; week 1 is the week containing the first Thursday). EEX labels GB week contracts "2026W53", "2027W04" and so on [U3]. For example, 2026W53 runs from 28 Dec 2026 to 3 Jan 2027, and 2027W01 starts Mon 4 Jan 2027.
- EFA week numbers are the same as ISO week numbers [U6]. EEX GB week N is therefore also EFA week N.
- **Week 53** exists only in 53-week ISO years (2015, 2020, 2026, 2032, 2037 …), so it has no counterpart in most earlier years.
- A week contract's "expiry month" in EEX data is the month of its LTD, not its delivery month. For example, 2026W53 has expiry year/month 2027-01 and LTD 30 Dec 2026, which is odd [U3]. **Identify weeks by ISO year + week, never by expiry month.**

---

## 8. Other things the app must get right (Q8)

1. **Use the right spot series for realisations.** The EEX settlement reference is the **EPEX SPOT GB hourly (60-min) day-ahead auction in GBP/MWh**. Do not use N2EX, the EPEX 30-min auction or BSC system prices. Volue's UK spot series may come from either exchange, so the curve's source must be checked (§10).
2. **The forecast-to-contract aggregation rule** (EUR, CET-labelled, hourly or 15-min):
   - Base value of a period = arithmetic mean of all forecast values in [first delivery day 00:00 CE(S)T, last delivery day + 1 00:00 CE(S)T).
   - Peak value = arithmetic mean over CE(S)T hours 08:00–20:00 on Mon–Fri dates (CET date) in the period, **holidays included**.
   - With 15-min data, average all quarter-hours (equal weights). This gives the same result as averaging to hourly first, as long as no quarter-hours are missing.
   - Use the mean of all hours, not the mean of daily means. The two differ on 23 h and 25 h days.
3. **"CET" must mean DST-aware CE(S)T**, i.e. Europe/Berlin or Europe/Oslo rules, not fixed UTC+1. The mapping "EFA day = CET date" only holds for DST-aware CET. **Verify that Volue's "cet" curves return +02:00 offsets in summer.** Volue's docs show offset-aware timestamps (e.g. "+01:00"), but I found no explicit statement of the DST rule [U15]. Recommendation: store everything internally in UTC, and derive delivery days and peak flags via the Europe/Berlin zone (or Europe/London + 1 h; the results are identical).
4. **Currency:**
   - EEX GB closes, the EEX GB settlement index and EPEX GB spot are all **GBP/MWh**. The Volue fundamental forecasts are EUR.
   - Recommended convention: keep every series in its native currency and convert at comparison time with an explicit, documented FX series. The default is the **ECB euro reference rate (EUR/GBP)**, published "at around 16:00 CET every working day" (concertation around 14:10 CET), "for information purposes only", with none on TARGET closing days [U18].
   - For forward comparison (forecast vs a close on date t), convert with the FX rate of date t or the latest available rate, rolling forward over non-TARGET days.
   - For historical realisations (spot vs past futures), stay in GBP where possible, so that FX moves do not distort the distributions or trends.
   - Converting a whole scenario distribution with a single rate is linear, so percentiles and ranks are preserved.
   - Volue may offer its own FX curves, which could be used instead. Record the choice in the PRD.
5. **Historical regimes:**
   - Up to 31 Dec 2020 the GB 60-min auction was coupled in SDAC. From 2021 it is a separate local auction with an earlier gate closure [U9]. This is a structural break worth flagging in trend views.
   - EEX GB futures have existed since well before 2023 (the ISINs DE000A163… suggest about 2016, unverified). Closing-price history depth in Volue has to be checked.
   - GB uses GBP throughout, so there is no currency break.
6. **Matching "the same period in earlier years"** is easy for EEX data: same Gregorian month, quarter, season or year label, same ISO week number, same date (see rules R7–R9). Month lengths differ (Feb 28 vs 29 days, DST hour counts), which is harmless for averages.
7. **ICE and OTC EFA data, if ever ingested,** must not be mixed with EEX periods of the same name. EFA "Jan-27" (4–31 Jan) is not EEX "Jan-27" (1–31 Jan).
8. **Missing series:** UK liquidity is concentrated in months, quarters and seasons. EEX day and week futures exist, but Volue may not return every maturity. The rules for other areas apply here too.

---

## Implications for the app (testable rules)

**R1: Contract universe (UK, EEX via Volue).**
- Base: Day, Week, Month, Quarter, Season, Year.
- Peak: Week, Month, Quarter, Season, Year.
- There is no peak day and no weekend contract in the Volue universe. EEX lists weekends, but Volue does not offer them.
- Seasons exist at EEX (Win = Oct–Mar, Sum = Apr–Sep). Include them if Volue provides series; treat their absence as "not available", not as an error.
- Day horizon: 7 days. Week horizon: 4 weeks. These are user choices, and EEX lists the current week plus 4 and about 10 days.
- Any contract may have no series. Handle that gracefully.

**R2: Delivery-day definition.** A UK delivery day D = [D 00:00, D+1 00:00) in Europe/Berlin local time = [D−1 23:00, D 23:00) in Europe/London.
- Test: D = 2026-03-29 has 23 h, D = 2026-10-25 has 25 h, D = 2027-01-15 has 24 h.
- Test: the UTC start of D = 2026-07-01 is 2026-06-30T22:00Z.

**R3: Period boundaries (Gregorian, in delivery days).**
- Month m/y = days 1..last of the Gregorian month.
- Quarter = 3 Gregorian months (Q1 = Jan–Mar …).
- Winter season "Win-y" = 1 Oct y .. 31 Mar y+1. Summer "Sum-y" = 1 Apr .. 30 Sep y.
- Year = 1 Jan .. 31 Dec.
- Week "yyyy-Www" = ISO week Monday..Sunday.
- Day = one delivery day.
- Tests (base hours): Jan-2027 = 744, Mar-2026 = 743, Oct-2026 = 745, Q1-2027 = 2159, Win-2026 = 4368, Sum-2027 = 4392, Cal-2027 = 8760, 2026-W53 = 28 Dec 2026..3 Jan 2027 = 168.

**R4: Peak rule.**
- An hour (or quarter-hour) is peak if its Europe/Berlin local time is in [08:00, 20:00) and its Europe/Berlin date is Mon–Fri. **There is no holiday exclusion.**
- Equivalently: Europe/London time in [07:00, 19:00) on a Mon–Fri London date.
- Tests (peak days): Jan-2027 = 21, Dec-2026 = 23, Cal-2027 = 261, Q1-2027 = 64, Win-2026 = 130, Sum-2027 = 131, Peak Week 2026-W53 = 28 Dec 2026–1 Jan 2027 = 5 days / 60 h.
- Test: a peak day always has 12 h, including on DST weekends (which are not peak days anyway).

**R5: Aggregation.** Contract-period value = unweighted arithmetic mean of all hourly (or quarter-hourly) values in the period's base or peak hour set. Use this for both forecast scenarios and realised EPEX GB 60-min day-ahead prices. Never average daily averages.

**R6: Time zones and DST.**
- Store in UTC and derive delivery dates via Europe/Berlin.
- Assert that the Volue "cet" timestamps are DST-aware: the offset is +02:00 for a July timestamp.
- UK local time is always Europe/Berlin − 1 h. Never apply a separate UK DST shift on top of CET-labelled data.

**R7: Same period in earlier years (EEX/Gregorian).**
- Month, quarter, season and year: same label, year − k.
- Week: same ISO week number in ISO year − k. **ISO week 53 has no counterpart in a 52-week year.** Mark it "no comparable period" and offer no silent substitute; a fallback could be a user option.
- Day: same calendar date in year − k. 29 Feb only matches leap years; mark it as having no counterpart otherwise.
- For seasons, Win-y matches Win-(y−k), i.e. Oct y−k .. Mar y−k+1.

**R8: EFA periods (only if EFA or ICE data is ever added; not needed for EEX/Volue).**
- EFA month m of EFA year y = ISO weeks [start_m .. end_m], with week counts [4,4,5,4,4,5,4,4,5,4,4,5]. December gets +1 week when the ISO year y has 53 weeks.
- EFA quarter = 3 EFA months. EFA Summer-y = W14..W39 of y. EFA Winter-y = W40 of y .. W13 of y+1.
- Matching across years uses the same EFA month, quarter or season label. Lengths may differ: Dec is 35 or 42 days, and Winter is 182 or 189 days.
- Tests:
  - EFA Jan-2027 = 4..31 Jan 2027 (672 h).
  - EFA Q1-2027 = 4 Jan..4 Apr 2027 (2183 h).
  - EFA Dec-2026 = 23 Nov 2026..3 Jan 2027 (42 days).
  - EFA Winter-2026 = 28 Sep 2026..4 Apr 2027 (4536 h).
  - EFA Jan-2016 starts Mon 4 Jan 2016. EFA Jan-2013 starts Mon 31 Dec 2012.

**R9: Contract identity.** Key contracts by (area, load = base|peak, period type, delivery start date in delivery days, delivery end date), not by EEX expiry month. This makes weeks crossing a year boundary (2026-W53) and LTD-based labels unambiguous.

**R10: In-delivery contracts.** The current month and current week can have closes during delivery, until their LTD. Quarters, seasons and years never trade in delivery, because they cascade 3 ECC business days before. Whether Volue returns in-delivery closes must be detected from the data, as for the other areas.

**R11: Currency.** UK futures and spot prices are in GBP/MWh and forecasts in EUR/MWh. Convert explicitly with a dated FX series: the ECB reference rate by default, or a Volue FX curve. Show which rate and date were used. Keep historical-realisation analytics in GBP by default.

**R12: Realised-price source.** The realised UK price used for "historical realisations" must be the EPEX SPOT GB 60-min day-ahead price, because that is the EEX settlement index source. If Volue only provides N2EX, flag the basis mismatch in the UI and the docs.

---

## Confidence / unverified

| Item | Confidence | Note |
|---|---|---|
| EEX GB contract set (base D/WE/W/M/Q/S/Y, peak W/M/Q/S/Y); Gregorian months, seasons and years; ISO weeks | **High** | Contract specification 0106a [U1] plus the per-contract delivery dates in the EEX contract-details file [U3] |
| EEX GB delivery day = 00–24 CE(S)T = EFA day; peak 08–20 CE(S)T = 07–19 UK; bank holidays included | **High** (with one caveat) | [U2], [U8] and the [U3] day counts. **Caveat:** spec §1.1.3 (since 0093a, Dec 2024) says "local time of the respective market area", which literally conflicts. I believe it is generic wording, but it has not been confirmed with EEX. Suggested check: recompute one published EEX GB Peak Month final settlement price from hourly EPEX GB prices with both hour definitions. I could not do this here because I had no access to hourly GB prices, and the FSP PDF's table layout did not extract cleanly. |
| EFA weeks = ISO weeks; 4-4-5 months; 6-week December in 53-week years; seasons W14–39 / W40–13 | **High** | ICE EFA Calendar 2011–2019 [U6] and ICE Rules W.3 [U5]. The ICE calendar's printed week-number row lists only 1–52 for 2015 although it shows 53 Monday columns. The extra week sits under December, consistent with the ICE rule. The EFA calendar is a market convention with no current "official" maintainer: Wikipedia says it "was officially only valid until October 2014 but is still abundantly used" [U14]. |
| EFA block clock times and DST handling inside block 1 | **High** | NESO [U10], [U11] |
| Settlement index = EPEX GB hourly 60-min day-ahead auction, GBP, arithmetic mean | **High** for the current rule | [U1], [U2]. Releases before 2023 were not checked, and I have no evidence either way about any earlier N2EX-based settlement. |
| GB gate-closure change in 2021 (11:00 GMT → 09:20) | **Low/medium** | Secondary search snippet only |
| ICE UK power: currently lists Gregorian base/peak (physical); whether EFA-version products are still listed | **Medium** | The Section W rulebook (amended up to 2014) still defines EFA products, but I found no current EFA product page |
| No UK power on ICE Endex | **Medium** | Based on absence in searches |
| Volue "cet" curves are DST-aware CE(S)T | **Unverified** | Must be tested via the API (R6) |
| Volue's UK series come from EEX GB (Gregorian) and not ICE/EFA; Volue's UK spot series source (EPEX 60-min vs N2EX) | **Unverified** | Check the curve metadata: the hour count of a "Jan" contract should be 744, not 672, and the curve description should name EPEX |
| Whether Volue returns closes for in-delivery GB contracts | **Unverified** | Detect from the data |
| EEX GB futures launch year (~2016 from ISINs) | **Low** | Not needed for the rules |

---

## Sources (all accessed 2026-12-15)

- [U1] EEX, *Contract Specifications*, Release **0106a**, 20.11.2026 (English; the German version is binding). https://www.eex.com/fileadmin/EEX/Downloads/Rules/Contract_Specifications/20261120_EEX_Contract_Spezifications_0106a_E_FINAL.pdf. The power sections are identical to release 0105a, 02.10.2026: https://www.eex.com/fileadmin/EEX/Downloads/Rules/Contract_Specifications/20261002_EEX_Contract_Spezifications_0105a_E_FINAL.pdf. German 0106a, checked for the "lokalen Zeit" wording: https://www.eex.com/fileadmin/EEX/Downloads/Rules/Contract_Specifications/20261120_EEX_Kontraktspezifikationen_0106a_D_FINAL.pdf
- [U2] EEX, *Benchmark Statements*, Release **020a**, 02.09.2026. https://www.eex.com/fileadmin/EEX/Downloads/Trading/Benchmark/20260902_Benchmark_Statements_020a.pdf
- [U3] EEX, *Contract Details* data file, dated 2026-12-10 (xlsx; delivery dates, LTDs, delivery days and contract sizes per listed contract). https://www.eex.com/fileadmin/EEX/Downloads/Trading/Specifications/Contract_Details/eex-contract-details-xls-data_20261210.xlsx
- [U4] EEX, *Power Futures* product page (GB Power Future section). https://www.eex.com/en/markets/power-derivatives-market/power-futures
- [U5] ICE Futures Europe, *Contract Rules: Section W – Electricity Contracts* (UK Base/Peak Electricity Futures, EFA and Gregorian; amended up to 3 Sep 2014). https://www.ice.com/publicdocs/contractregs/33_SECTION_W.pdf
- [U6] ICE, *U.K. Electricity – EFA Calendar 2011–2019* (PDF; Web Archive copy 2016-03-04 of https://www.theice.com/publicdocs/EFA_Calendar.pdf). https://web.archive.org/web/20160304225947/https://www.theice.com/publicdocs/EFA_Calendar.pdf
- [U7a] ICE, *UK Base Electricity Future (Gregorian)* product page. https://www.ice.com/products/20788778/UK-Base-Electricity-Future-Gregorian
- [U7b] ICE, *UK Peak Electricity Future (Gregorian)* product page. https://www.ice.com/products/20799523/UK-Peak-Electricity-Future-Gregorian
- [U8] EPEX SPOT, *Description of EPEX SPOT Markets Indices*, updated July 2020. https://webshop.eex-group.com/sites/default/files/2020-07/EPEX%20SPOT%20Indices%202020-07_5.pdf (the May 2019 edition has the same GB definitions: https://www.epexspot.com/sites/default/files/download_center_files/EPEX%20SPOT%20Indices%202019-05_final.pdf)
- [U9] EPEX SPOT, *Focus GB* web page (no date shown). https://www.epexspot.com/en/focus-gb
- [U10] National Grid ESO, *Dynamic Containment – Glossary of Terms and Rules of Interpretation* (consultation draft, 2020; definitions of EFA Block and EFA Day). https://www.neso.energy/document/175281/download
- [U11] NESO, *Dynamic Response Services Provider Guidance* v.14, June 2026 (EFA 1 example). https://www.neso.energy/document/276606/download
- [U12] UK Government, *When do the clocks change?* https://www.gov.uk/when-do-the-clocks-change
- [U13] Directive 2000/84/EC on summer-time arrangements, Arts 2–3 (01:00 GMT start and end). https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32000L0084. The page did not render in the fetch tool; the content is from established knowledge, and it is consistent with [U12] and the numerical check with IANA tz data.
- [U14] Wikipedia, *Electricity Forward Agreement* (secondary; cites the ICE EFA calendar). https://en.wikipedia.org/wiki/Electricity_Forward_Agreement
- [U15] Volue Insight docs, *Curves & Data Access*. https://docs.volue.com/data-and-forecasts/volue-insight-timeseries/guides/curves
- [U16] EEX, *Contract Specifications* history archive, including release **0081b** (09.01.2023) and the introduction of the "local time" wording in **0093a** (19.12.2024). https://www.eex.com/fileadmin/EEX/Downloads/Rules/Contract_Specifications/20261120_EEX_Contract_Specifications_History.zip
- [U17] EEX, *Customer Information – Final Settlement Prices for Financial Power Futures Oct 2026*, 2026-11-02 (shows GB Base FUBM and GB Peak FUPM, Oct 2026, GBP). https://www.eex.com/fileadmin/Global/News/EEX/EEX_Customer_Information/2026/20261102_Customer_Information_-_FSP_Financial_Power_Futures_Oct_2026.pdf
- [U18] ECB, *Euro foreign exchange reference rates*. https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
