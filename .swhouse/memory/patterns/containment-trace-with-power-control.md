---
discovered: 2026-12-20
cycle: 013
applicability: "Checking that an extended component with its extensions switched off behaves exactly like the base component (evolved Trader level against the vendored Trader, E2/E3/E6 parity checks)"
---

## Problem
"With the extensions off it gives the same result" is easy to make true by construction and hard to measure. In cycle 013 the first containment check returned 0 differences because every write sat inside an `if` on the parameter: switched off, the extension ran no line ([[2026-12-20-containment-check-true-by-construction]]). A trace with few fields also hides real differences.

## Solution
1. **Execute the formulas** of each extension also when switched off (`κ = 0`, `α = 0`, `δ = 0` computed, not skipped), so the check measures the reduction, not the absence of code.
2. **Full trace per bar, compared bit for bit:** decision `a_t`, `Trader` state, capital and prices as hex binary64, invested share, stop loss and take profit written in the `Trader`, open positions, closed positions with time, price, reason and net gain, new ledger operations, statistics. Exclude only fields that are non-deterministic by construction (`Position.id`, values from `Date.now()`; see [[consilium-trader-accumulation-and-costs]]).
3. **Power control:** for each extension run a deliberately wrong switch-off value (e.g. a share one ulp below the constant, `0.99617` instead of `0.9961710547935216`) and record whether the trace sees it. A "not seen" is a declared limit of the data, not a pass (cycle 013: `f = 0.99` partial sell equals a full sell while positions are fewer than 100, so the data cannot distinguish it).
4. **Proof in words** for "every admitted series": the script covers only the series it runs (cycle 013: G1 and 20 random genomes × ENI and 4 fictitious series × 2 constant sets = 210 runs, 107,520 bars per configuration); the general claim rests on a term-by-term argument (`0 · n = 0` with finite `n`, `(b + 1) + 0 = b + 1`, `NaN` excluded by the finiteness check). Write the computation order of each new threshold term, since it is part of the decoder version.
5. The verifier repeats it from scratch in another language ([[clean-room-recomputation-other-language]]): cycle 013 Step 9, 0 differing runs on 210, power control with the same seen/not-seen result in 21 rows of 21.

## Example
Cycle 013, `docs/architecture/genome-decision-rule.md` 9.1-9.4; scripts `/home/luca/Workspace/swarmtrader-r4-work/ref/check-containment.mjs` (Node) and `verify/containment.py` (Python). Adding share, stop loss and take profit to the trace made the one-ulp wrong share visible (152 runs of 210), which the first trace did not see.

## Known limitations
- A trace equal on the data proves the reduction only on those data; the proof in words is still needed.
- When an extension writes a value only on some bars (the share only on `buy` bars), say so: a verifier that writes it at every bar gets different counts (cycle 013 D5).
