---
date: 2026-12-20
cycle: 013
title: Decision rule (R4, issue #8) — multiple positions allowed, two Trader levels with exact containment, adapter counts as extended Trader, base level stateless
status: active
superseded_by: null
---

## Context
Cycle 013 (R4, issue #8, epic #4) studies how the linear score of the 7 inputs ([[2026-12-17-genome-encoding-lin7]]) becomes one of `buy`, `hold`, `sell`: thresholds, role of the open position, invested share, stop loss, take profit, warm-up. Document: `docs/architecture/genome-decision-rule.md`. The operator (Luca) answered two rounds of questions on 2026-12-20, before the document was written. Source: `cycles/current.md` of cycle 013, blocks "Risposte dell'operatore alle domande dello Step 1" and "… dello Step 5" (archived as `cycles/archive/cycle-013.md` when the cycle closes).

## Decision
After Step 1 (2026-12-20):
1. **Multiple positions allowed.** The equations also cover repeated buys that accumulate positions, as the vendored `Trader` does today (each `buy` invests the share of free capital and opens a position; `sell` closes all of them; see [[consilium-trader-accumulation-and-costs]]).
2. **Two `Trader` levels.** The proposal has a **base level** that works with the vendored `Trader` as it is, and an **evolved level** (partial sells, signal-linked share, trailing stops, time exits, …) that **contains the base level**: with its extensions switched off it gives exactly the same decisions and executions. The evolved level is evaluated after the base level, with its costs declared (an extended `Trader` in Consilium too for E3, separate evolutions per `Trader`, E6 parity on the base level, `Trader` type inside the decoder version per reading L2 of R3). The vendored code is not changed: an extended `Trader` is a new component. Purpose: compare with Consilium and the FSM genome on today's `Trader` (E4, E6) and later measure the gain of a more evolved `Trader`.

After Step 5 (2026-12-20):
- **Q-L1 — the adapter is an extended `Trader`.** A strategy component that writes public fields of the vendored `Trader` (invested share, stop of open positions, state to cancel a pending buy) does **not** count as "the `Trader` as it is"; it is one way to build the evolved level, with all its costs.
- **Q-L2 — strategy state only in the evolved level.** The **base level stays stateless**: memory only in the indicators, no portfolio state supplied by the engine, as Q2 of R1 ([[2026-10-18-genome-form-linear-score]]). The number of open positions and strategy memory (previous score, counters) are allowed **only in the evolved level**, as extensions that switch off. Q2 of R1 is unchanged for the base level.
- **CAGR in milliseconds — note to R5 (#9)**, no new issue ([[consilium-time-unit-milliseconds]]).

## Not decided (open at Step 10 of cycle 013)
Luca has **not** yet answered Q12-Q16 of the document (invested share, stop loss and take profit, warm-up, ATR and gates, first extensions of the evolved level) nor confirmed the proposed base rule (two thresholds `b ± 1` on the vendored `Trader`, 15 genes, `Number.isFinite(s_t)` check, schema `lin7-a1-v1` unchanged). The document's proposals are proposals, not decisions; record the choices here (or in a new entry) after the Human Verification block.

## Rationale
Keeping a base level on today's `Trader` preserves comparability with Consilium and the FSM genome; exact containment makes the gain of the evolved level measurable as a difference against the same base. Treating the adapter as an extended `Trader` keeps "base level" equal to the behaviour of today's `Trader`, since with extensions on the executions are no longer those of Consilium.

## Consequences
- With Q-L2, the two-threshold rule is the only rule family compatible to the letter with Q2 of R1 and with Q5 of R3 at the base level.
- Every evolved-level extension needs its switch-off value and an exact reduction to the base level, checked by a script that can fail ([[containment-trace-with-power-control]]).
- E2 implements the base level once; E3 needs the same extended `Trader` in Consilium if the evolved level is used; E6 parity is required on the base level.

## Confidence
High (explicit operator answers, recorded in the cycle file the same day).
