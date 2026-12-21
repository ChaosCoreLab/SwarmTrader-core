---
date: 2026-12-20
cycle: 013
title: A containment check that could not fail, and a trace too poor to see a real difference
severity: high
logged_at: Step 10 (from the cycle file; found by the Critic at Step 5, fixed by the Builder at Step 7 before the document reached the verifier or Luca)
---

## What happened
In cycle 013 (R4) the Explorer (Step 4) measured the "adapter" extensions of the evolved `Trader` level and reported **0 different traces** with the extensions switched off, as evidence of exact containment of the base level.
- **True by construction (Critic A-2):** in `step4-explore.mjs` (205-221) every write was inside an `if` on the parameter, so switched off the adapter executed no line; 0 differences was a tautology. Rerun with the formulas executed: still 0 differences, but **also 0 with a deliberately wrong switch-off value** (`q0 = 0.99617` instead of `0.9961710547935216` on G1): the trace could not see a wrong value when `floor` of the budget did not change.
- **Trace poorer than its definition (Critic M-7):** the snapshot compared state, capital and positions but not the decision `a_t`, closing prices and reasons, statistics or the ledger. With that trace the containment error A-1 ([[2026-10-18-identity-claims-imprecise]], recurrence of cycle 013) would not have been seen on bars with no open position and state already `SELLING`.

## How it was handled
The Builder rewrote the check (`ref/check-containment.mjs`) with the formulas executed, the full trace including share, stop loss and take profit written in the `Trader`, and a power control per extension; with share, SL and TP in the trace the one-ulp wrong share became visible (152 runs of 210). The containment claim was also stated "in words", term by term, for every admitted series. The Scientist redid it in Python at Step 9 (0 differing runs on 210, same seen/not-seen pattern). The Owner meanwhile classified the adapter as an extended `Trader` (Q-L1, [[2026-12-20-decision-rule-trader-levels]]).

## Prevention
Before citing "0 differences" as evidence, ask whether the check can fail: run it once with a known-wrong input and record that it fails. For switch-off equivalences use [[containment-trace-with-power-control]]. A trace is defined once (in the document) and the script compares exactly that definition, not a convenient subset. Same family as a test that never runs its assertion: the result says nothing about the claim.
