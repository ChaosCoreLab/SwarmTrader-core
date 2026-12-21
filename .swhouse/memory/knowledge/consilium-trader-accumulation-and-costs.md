---
discovered: 2026-12-20
cycle: 013
topic: What repeated buy and sell signals do in the vendored Consilium Trader, how the bought quantity and the costs are computed, and which inputs it accepts silently
---

Facts read on `src/vendor/consilium/trader.js` and `portfolio.js` (identical to Consilium `experiment/lb77` at `2ec7237`, diff empty) in cycle 013 (R4, issue #8), measured with the vendored `Trader` by the author's scripts and recomputed independently in Python at Step 9. Line numbers are the vendored files'. Document: `docs/architecture/genome-decision-rule.md`, chapter 2 (F-code-1 … F-code-7) and 11.2-11.6. Timing of orders and execution prices: [[consilium-trader-order-timing]]; the `isHolding()` flag: [[consilium-holding-semantics]].

## Repeated signals
- **Every executed buy opens a new position**, with its own stop loss and take profit computed from that entry (`portfolio.js` 13-19, 195-199); the budget is the invested share times the **free** capital (`trader.js` 373). Repeated `buy` decisions therefore **accumulate** positions. The FSM genome does it too: on the ENI replay 38 positions, at most 3 open together, 1,326 of 2,516 bars with more than one. A two-threshold rule with the FSM constants opens up to 34 together; with the FSM invested share and stops off (K3), at most 2.
- **A sell on signal closes all positions** at `(O+H+L+C)/4` of the next bar and counts **one** win or loss for all of them (`portfolio.js` 207-242, 223-226); stop loss and take profit count one per position (313-315). Win rates of rules that accumulate and rules that do not are not comparable (note for R5).
- **Pending buy after a failed buy.** `buyOperation` returns without changing state when the quantity is ≤ 0 (`trader.js` 386-387): the state stays `BUYING`, `hold` does not touch it, and the order executes **by itself** at a later bar when the free capital allows it (for example after a take profit). Only a successful buy (`HOPING`, 396) or a `sell` (`SELLING`, 404) changes it.
- **A `sell` with no open position cancels the pending buy**: it sets `SELLING`, and `update` calls `sellOperation` only when positions exist (440-441), so nothing is sold but nothing is bought either. A rule that ignores `sell` without positions (Allen-Karjalainen automaton, "R-C") therefore does **not** behave like the plain two-threshold rule, and a failed buy can stay pending forever under it.
- After a buy executes the state is `HOPING`; the next `buy` decision sets `BUYING` again.

## Quantity and costs
- **Quantity** (`Broker.buy`, `trader.js` 88-93, 96-140, 395): budget = share × free capital; `n` starts at `floor(budget / open)` and is decreased by 1 until `n × open` plus commission and Tobin tax fits in the budget. Example (genome G1 on ENI, 10,000 € initial capital, `fixedGenomeGA.js` 5): budget 9,961.71 €, attempts 748, 747, **746** shares.
- **The Broker ignores the costs passed to the `Trader` constructor**: the constructor receives commission, Tobin and tax (326-328) but builds `new Broker()` (335) with its defaults: commission 0.19 % with minimum 2.95 € and maximum 19 €, Tobin tax 0.1 % on each order, capital-gains tax 26 % (21-23, 88-93).
- **Dust orders:** below `2.95 / 0.0019 = 1,552.63 €` the minimum commission is more than 0.19 % of the order. With the FSM constants 84 of 190 buys of the two-threshold rule are dust; how many depends on both the invested share and the rule (none if the rule allows one position only). A sell on signal pays one commission for all positions (`trader.js` 165); automatic closes of one bar pay one commission together (215).
- The FSM invested share is exactly `99.61710547935216 / 100 = 0.9961710547935216` (`genome.js` 18-24, 44-47), take profit `5.8 / 100 = 0.057999999999999996`; writing 0.99617 changes the trace in 3 of 105 runs.

## Inputs accepted silently
- **Invested share outside (0, 1] or not finite:** `Broker.buy` adds the position (`trader.js` 124) **before** `buyOperation` checks the capital (389-392). Share 1.5 → a position of 1,172 shares with capital unchanged and state still `BUYING`, i.e. a free position at every bar; `NaN` → quantity and capital `NaN`; `+∞` → quantity ∞, capital unchanged; `-∞` → no buy, state `BUYING`. Any computed share must be checked finite and in (0, 1] before it is written.
- **`TP = Infinity` does not survive JSON:** `toJSON` writes `null`, `Position.fromJSON` reads `null` back and `max >= null` is true, so take profit fires immediately (`portfolio.js` 125-164). Harmless while no `Trader` passes through JSON (none does in this repository outside `src/vendor/`); whether Consilium serialises traders during evolution is for E3 to check.
- `SL = 1` gives a stop price 0, which never triggers only if every low is > 0 (`dataTrainer.js` 34).
- Score `±Infinity` gives `buy`/`sell` with strict comparisons; only `NaN` gives `hold` by accident. A rule should test `Number.isFinite(s_t)`.

## Non-deterministic fields
`Position.id` is `pos_${Date.now()}_${counter}` (`portfolio.js` 22) with a **module-level** counter (line 7) that grows across runs in the same process; `_getTimestamp` falls back to `Date.now()` when `t` is not finite (`trader.js` 31-35). A trace meant to compare two runs bit for bit must exclude ids and require finite `t` (see [[containment-trace-with-power-control]]).

Time units of `getHoldingPeriodDays` and `getYearlyPerformance`: [[consilium-time-unit-milliseconds]].
