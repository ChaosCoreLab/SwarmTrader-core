---
discovered: 2026-12-20
cycle: 013
topic: Bar time is in milliseconds in SwarmTrader, while the vendored Trader's day and year helpers divide by seconds
---

In SwarmTrader the bar time `t` is in **milliseconds**: `dataTrainer.js` 66 uses `Date.parse`, and `StockData` is built from an ISO string (`stockStream.js` 20). The vendored helpers divide by the number of **seconds** in a day or a year:

- `Portfolio.getHoldingPeriodDays` (`src/vendor/consilium/portfolio.js` 78-80): a position held from Friday to Monday reads as **3,000 "days"**.
- `Trader.getYearlyPerformance` (`trader.js` 470), used as the strategy's `getCAGR` (`src/engine/strategy.js` 62-64): on the ENI replay of genome G1 with the two-threshold rule the period reads as **9,995.9 "years"** and the CAGR as **-0.0089 %**.
- Consilium `experiment/lb77` `portfolio_v2.js` (289, 298-299) and the time exit `maxDays = 30` of `trader_v2.js` (line 376) use the same divisor: with `t` in ms, 30 "days" are 43.2 minutes, so the exit would fire at the next bar.

Consequences:
- For one fixed period the CAGR so computed is an increasing function of the total return, so it does **not** change the ranking of genomes on the same series; its values, and means or deviations across periods of different length, are wrong. Passed to R5 (fitness, issue #9) as a note; operator decision of 2026-12-20: no new issue, no change to the vendored code ([[2026-12-20-decision-rule-trader-levels]]).
- A time-based exit or any holding-time feature must be defined **in bars** (index of the entry bar), never through `getHoldingPeriodDays` or `maxDays`.
- Whether Consilium itself feeds milliseconds to these helpers was not verified (read only in `portfolio_v2.js` and in the generated data of `index.js`).

Source: cycle 013, Step 5 (F-code-7, M-3), recomputed at Step 9; document `docs/architecture/genome-decision-rule.md`, F-code-7 and chapter 10. Related: [[consilium-trader-accumulation-and-costs]].
