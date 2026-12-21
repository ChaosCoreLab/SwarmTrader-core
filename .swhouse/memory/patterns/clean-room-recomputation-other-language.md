---
discovered: 2026-10-19
cycle: 011
updated: 2026-12-21 (cycle 013 — vendored Trader rewritten in Python, imports checked both ways); 2026-12-17 (cycle 012 — false independence: author importing the verifier's library); 2026-11-15 (cycle 012 — hashes and canonical texts byte for byte; Node/Python differences)
applicability: "Verifying a document whose numbers were produced by the author's scripts (Step 9 of research cycles)"
---

## Problem
A verifier who runs or reads the author's scripts inherits their conventions and bugs: the check confirms the scripts, not the document. Conventions that the scripts know but the text does not say stay invisible.

## Solution
1. The author keeps implementations in `ref/` and outputs in `out/`; the verifier works in a separate `verify/` and **does not read or run** `ref/` or `out/` (see [[persistent-research-work-folder]]).
2. The verifier rewrites the computations **in another language** (cycle 011: author in Node `.mjs`, Scientist in Python run with `python3 -I`), from the formulas **written in the document** and from the raw data only (the toy dataset regenerated from the rule stated in the text and compared with the JSON: 100/100; the ENI snapshot read-only).
3. Tables are parsed from the Markdown and compared cell by cell at the rounding shown; text numbers are listed and recomputed; identities are re-proved by hand.
4. Every mismatch is either a defect of the document or an **undeclared convention**; both are reported.

## Example
Cycle 011 Step 9: 1,041 table values and about 110 text values recomputed, 0 differences; the method found what a re-run could not: the synthetic series was not reproducible (seed given, generator not; D1), the ENI checks used an unwritten convention (first 100 bars excluded, 40/60 split of the rest; D4), several secondary numbers had undeclared parameters (D12). All were fixed by declaring them in the document. The Builder's wrong first wording of identity I5 had already been caught by the Optimizer redoing it by hand ([[2026-10-18-identity-claims-imprecise]]).

## Cycle 012 (R3, genome encoding)
Same set-up (author in Node `ref/`, Scientist in Python `verify/`, run with `python3 -I`, `ref/` and `out/` read only after finishing, section 8 of Step 9). About 330 deterministic values recomputed, **0 differences**: the 10 SHA-256 hashes and the 3 canonical texts **byte for byte**, the hex table, worked examples bit for bit, 0 invalid children on 100,000 per operator with Python's own generator. What only the second language could show: Node and Python give different `c = f(τ)` in 7.6 % of cases (0 decisions changed) and decimal JSON differs between them ([[float-serialisation-node-python]]). Defects: 0 Critical or High, **3 Medium** (D1 "same hash ⇒ same decisions" true exactly only with the proposed 15-gene form; D2 decoder not fixing `c = f(τ)` to the bit; D3 "24 bits of mantissa" ambiguous), **8 Low** (D4-D11: a catalog count, statistics from one series, a source status, a line range, two unmarked author choices, undeclared constructions behind statistics, a source attributed to both languages, 77163 → 77164). Statistical numbers built on unwritten constructions reproduced only in order of magnitude (D9), as in cycle 011's D12.

## False independence (cycle 012, after the Owner's choices)
The separation of `ref/` and `verify/` is only by instruction: the work folder is shared. In the rewrite after the Owner's choices the Builder reported a "independent recomputation in Python" (`out/check-rho.md`, 9/9) that **imported the Scientist's `verify/lib.py`**; earlier rounds had also rechecked new values "with the Scientist's library, read only". The Scientist flagged it in the next verification and the cycle file was corrected: it was a **cross-language check** (Node against Python), not an independent recomputation. Independence of the numbers came only from the Scientist's own verification, which used no Builder code. Rules:
- "Cross-language check" (same computation, two languages, shared code or shared author) and "independent recomputation" (another author, from the document only, no shared code) are different claims; write the one that holds.
- The author never imports code from `verify/`; the verifier never imports from `ref/`. The verifier lists every cross import found in either direction as a defect.
- Separate folders do not enforce it: check the imports (e.g. `grep -n "verify" ref/*`, `grep -n "ref/" verify/*`) before calling a result independent.

## Cycle 013 (R4, decision rule)
The Scientist rewrote in Python (`python3 -I`, standard library) the vendored `Trader`, `Broker`, `Portfolio` and `Stats` **from reading the JS code, not running it**, plus the 7 inputs, the rules R-A, R-C, R-C' and the 12 evolved-level extensions. **860 table cells, 0 differences**; containment 0 differing runs on 210 with the full trace ([[containment-trace-with-power-control]]). The import check of the cycle 012 rule was run both ways before calling the result independent (`grep -nE "ref/|/ref|\bout/" verify/*`: only a docstring; `grep -n verify ref/*.mjs`: none); the one cross-check that reused the repository engine (FSM genome, 2.5) was declared as a cross-check. Defects: 0 Critical or High, **1 Medium** (D2: the FSM invested share written rounded, 0.99617 instead of `99.61710547935216/100`, which changes 3-4 traces in 105), **10 Low** (among them an unwritten initial capital, an undeclared write-only-on-buy convention for the share, the random genomes' generator not written). Statistics over the author's random genomes reproduced only in outcome and order of magnitude, as in cycles 011 and 012.

## Known limitations
- Random series reproduce only with the same generator: when it differs, compare statistically over several seeds (cycle 011: 8 seeds) and accept "about" values in the text.
- Doubles the computing work; worth it where numbers are the product.
- Complements, does not replace, the source checks of [[independent-verification-chain-research]].
