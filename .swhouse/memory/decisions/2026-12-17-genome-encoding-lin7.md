---
date: 2026-12-17
cycle: 012
title: Encoding of the linear-score genome (R3, issue #7) — 15 genes, centre b, log memories with ratio gene, gene-wise crossover, self-adaptive Gaussian mutation, exact hex hash
status: active
superseded_by: null
updated: 2026-12-20 (cycle 013 — R4 constraints linked)
---

## Context
Cycle 012 (R3, issue #7, epic #4) specified how the linear-score genome ([[2026-10-18-genome-form-linear-score]]) with the 7 inputs chosen in R2 ([[2026-10-18-indicator-catalog-constraints]]) is encoded: genes, intervals, constraints, operators, symmetries, canonical form and hash. Document: `docs/architecture/genome-encoding.md`. The document asked eleven questions (Q1-Q11); Luca and Simone answered all of them in comments on the shared page between 2026-12-09 and 2026-12-17. Sources: the block `## Human Verification — 2026-12-17` of `cycles/archive/cycle-012.md` and the working copy `/home/luca/Workspace/swarmtrader-r3-work/reviews/risposte-luca-simone-2026-12-17.md` (shared doc rev 6, plus Luca's confirmation on Q10 the same day). General criterion stated by the Owner: **start with a simple genome and enrich it only when evolution can no longer improve.**

## Decision
Step 1 answers (2026-11-14, already constraints): the 7 inputs are **always active** (fixed length, no presence gene); duplicates are recognised **by behaviour** and **only flagged**, removal is E3's.

Q1-Q11 (2026-12-17):
- **Q5 thresholds — (a), confirmed:** centre `b`, thresholds `b + 1` and `b - 1`, no common scale between weights and thresholds, **15 genes**. If R4 introduces terms in absolute units, move to two free thresholds with a new schema.
- **Q6 memory — (a), confirmed:** memory gene `τ = ln(mean age)` (`τ = ln((1 - c)/c)`); a mutation step changes the mean age by the same factor at every memory.
- **Q1 actions without signals — (a), interval narrowed:** default actions allowed, `b` in [-2, 2] instead of [-5, 5].
- **Q7 two memories — different from the proposal:** gene `ρ = ln(slow age / fast age)` replaces `τ2`, `ρ` in [ln 2, ln 10]; the decoder computes `τ2 = τ1 + ρ`; the fast memory is first by construction, no swap; the hash is computed on the decoded memories `τ1`, `τ2`; extra constraint V6 `τ1 + ρ ≤` upper memory bound.
- **Q8 bounds — (a), upper bound changed:** mean age 0.5 to 50 bars for every input (`τ` in [ln 0.5, ln 50]), provisional: to be recomputed from the warm-up R6 fixes, before E3 starts; weight bounds W_i (19 to 300) to be recomputed for the new interval; `b` as Q1.
- **Q9 crossover — (b) gene by gene, different:** each gene from a random parent, validity check before evaluation; invalid child → redraw at most N times, then copy a parent; child step = geometric mean of the parents' steps. E3 measures how many children beat their parents and compares with block crossover if few do.
- **Q10 mutation — different:** Gaussian step; a value out of its interval (also for `τ1 + ρ ≤` upper bound) is **drawn again** until it fits (confirmed by Luca on 2026-12-17; truncation at the bound rejected); the step `σ` is a **self-adaptive meta-gene**, one per genome, fraction of each gene's interval, log-normal mutation with min and max, saved with the genome and **excluded from the hash**.
- **Q2 `Trader` numbers — (a), with notes:** provisional constants in E2 until R4 (and R5 for the invested share); to evaluate a phase with stop loss and take profit disabled and an a-posteriori tuning on the best genomes.
- **Q3 near-duplicates — (a):** exact hash only; no rounding key.
- **Q4 decision fingerprint — (a):** no fingerprint in R3; equal decisions on the evaluation data do not make two genomes duplicates (diversity on new data has value, e.g. a consensus of good genomes).
- **Q11 numbers in the hash — (a):** each number written as the 16 hex digits of its 64 bits, then SHA-256 (see [[float-serialisation-node-python]]).

**Author readings L1-L12 confirmed by Luca on 2026-12-17** («confermo tutte le letture L1-L12»; document section 10.1, alternatives kept as a trace): L1 canonical schema `lin7-a1-v1` unchanged (describes the decoded form); L2 `Trader` constants inside the `decoder` version (changing them changes every hash); L3 initialisation redraws `τ1` and `ρ` together until V6 holds; L4 one initial step `σ0` for all genomes; L5 each crossover attempt redraws all 15 genes; L6 after N + 1 failed attempts copy the first parent; L7 the copy keeps that parent's step; L8 a step out of [min, max] is drawn again; L9 mutate the step first, then the genes with the new step; L10 if V6 fails in mutation, redraw the pair `τ1`, `ρ`, also the gene not chosen; L11 provisional values N = 20, `σ0` = 0.05, limits 0.005-0.2, `λ` = 0.2582, `pm` = 1/15 in the tests; L12 the reasons given for Q3, Q11 and partly Q10 are the proposal's or the author's.

**Left open (document section 10.2), not decided here:**
1. Decisions during warm-up — R4 (R4-4) and R6; today `StrategyIndividual` decides from the first bar.
2. Values of the `Trader` constants — E2 (provisional), R4 and R5 (final); effect on hashes per L2.
3. `pm` and mutations with no gene chosen ((14/15)^15 = 0.355 with `pm` = 1/15) — E3.
4. Composition of the operators (crossover probability, mutation after crossover, children per pair, population, selection) — E3.
5. Save format (`ρ` or `τ2`, version of the bounds) — E2, with R6 for the bound.
6. Cap of the redraw loops (measured: 20 draws per gene, 24 rounds of V6; scripts' safety cap 1,000,000, never reached) — E2 and E3.
7. Recomputing W_i from the new bound (median `n/2`, Box-Muller variant) — E3 with R6.

## Rationale
The answers follow the "start simple" criterion: one centre gene instead of two free thresholds removes the common-scale symmetry and the degenerate cases; the ratio gene makes the fast/slow order impossible to violate; redrawing at the bounds avoids the pile-up of clamping and the bias of reflection; an exact hex hash is identical in Node and Python by construction. Gene-wise crossover and the self-adaptive step were preferred to the proposal (block crossover, fixed step with reflection) and are to be measured in E3.

## Consequences
- E2 implements genes, decoder (`τ2 = τ1 + ρ`), validity V1-V6/Vw/Vb/Vs, canonical form on the decoded memories, hex text and SHA-256 through the strategy contract ([[2026-10-11-strategy-contract]]); the save format carries `σ` outside the hash text.
- E3 owns N, `σ0`, step limits, `λ`, `pm`, operator composition, duplicate removal and the "same hash ⇒ same decisions" check; Consilium does not recognise duplicates today ([[consilium-duplicate-genomes]]).
- R4 keeps the rule homogeneous in weights and thresholds (or moves to two free thresholds with a new schema), decides whether invested share, stop loss and take profit become genes, and may normalise inputs for the known weight limit; R6 fixes the warm-up (about 150 bars for memories up to 50) and with it the final upper memory bound.
- R4 (cycle 013): Owner constraints of 2026-12-20 in [[2026-12-20-decision-rule-trader-levels]]; the document proposes the two-threshold rule `b ± 1` unchanged at the base level (15 genes, schema `lin7-a1-v1`) and answers points 1 and 2 of section 10.2 as questions Q12-Q14, **not yet decided** by Luca.
- The FSM genome stays the baseline; the merit of the encoding against it is untested.

## Confidence
High for the choices (explicit, recorded in two Human Verification blocks). Operator behaviour (0 invalid children on 100,000 per operator) verified by the author's scripts and independently in Python; evolutionary merit untested.
