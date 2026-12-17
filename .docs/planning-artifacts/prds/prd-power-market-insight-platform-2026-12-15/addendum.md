---
title: "PRD Addendum: Power Market Insight Platform — Module 4"
status: draft
created: 2026-12-15
updated: 2026-12-15
---

# PRD Addendum: Module 4 (Products & Signals)

Technical detail that informs architecture and implementation but does not belong in the PRD itself.

## Volue series naming

Series names follow a fixed pattern; other areas are reached by substituting the area code. Names below are examples given by the author for NO2.

| Data | Example series (NO2) | Notes |
|---|---|---|
| Realised spot, 15-min | `pri no2 spot €/mwh cet min15 a` | after the move to 15-minute day-ahead resolution |
| Realised spot, hourly | `pri no2 spot €/mwh cet h a` | before the move; history back to about 2012 |
| Realised spot, UK | `pri uk spot epex £/mwh cet h a` | **used**: GBP, hourly EPEX GB day-ahead auction = EEX settlement basis; longer history |
| (not used) | `pri uk spot epex €/mwh cet min30 a`, `pri uk spot nord-pool €/mwh cet min30 a` | converted to EUR, from newer 30-min auctions |
| EPAD close, month | `pri no2 base fut epad clo nasdaq €/mwh cet m ca` | |
| EPAD close, quarter | `pri no2 base fut epad clo nasdaq €/mwh cet q ca` | |
| EPAD close, year | `pri no2 base fut epad clo nasdaq €/mwh cet y ca` | |
| Forecast, EC ensemble | `pri no2 spot ec00ens €/mwh cet min15 f` | from the brief addendum |
| Forecast, EC monthly | `pri no2 spot ecmonthly €/mwh cet min15 f` | from the brief addendum |
| Forecast, long-term weather years | `pri no2 fwd weather30 €/mwh cet h f` | from the brief addendum |

- Area codes: `no1`…`no5`, `se1`…`se4`, `fi`, `dk1`, `dk2`, `de`, …; **SYS is `np`**.
- Whether the close series return values for contracts already in delivery is uncertain ("looks a bit mixed"). The implementation must handle both cases.
- Nordic series names did not change when Nordic power futures moved from Nasdaq to Euronext (trading on Euronext from 16 March 2026); the series content follows the venue change.
- Volue's DE spot series keeps its name across the 1 October 2018 split of the DE/AT zone; values before then are the joint DE/AT price.
- Volue describes UK month closes as "based on EEX settlement prices". EEX GB futures use Gregorian periods, not the EFA calendar.

## To verify once data access is set up

- Whether Volue's `cet` series are DST-aware (CET/CEST). The API documentation only says "CET".
- How far back Volue keeps historical forecast issues, per model and series. This bounds the earliest as-of time and how far back view C can draw the model for long-dated contracts.

## Research

- `research-nordic-de-contracts.md`: Nordic (Euronext, formerly Nasdaq) and German (EEX) contract specifications.
- `research-uk-contracts.md`: EEX GB contract specifications, the EFA calendar (not needed for EEX data), and test values for hour counts.
