---
date: 2026-11-15
cycle: 012
title: Problem statement of an open question held only outside the chosen interval and was reversed inside it
severity: high
logged_at: Step 12 (Librarian pass at close, proposal P7 of Step 11; from the cycle file, findings E2 of the Scientist and R3.1 of the third reader)
---

## What happened
In `docs/architecture/genome-encoding.md` (cycle 012, R3) the problem behind **Q6** (memory gene: `τ` = log of mean age, or `c` with a linear step) was stated as "the same step on `c` changes a short memory a lot and a long one little". The example came from Step 3 (Architect): Consilium's step ±0.05 from `c` = 0.99 (mean age 0.0101 → 0.0638 bars). But `c` = 0.99 is **outside** the interval of V1 later chosen for the memories (`c` in [0.0099, 0.6667]); **inside** it the same step weighs more on long memories (age × 0.88 from age 1, ÷ 2.7 from age 49). The reversed statement went unchanged from Step 3 to Step 10: the Critic (M16) and the Scientist checked the **arithmetic** of the example, which was right, and two simulated readers read it as given. It surfaced only in the third round (2026-11-15), when examples on invented data were added **inside the chosen intervals** (chapter 12.4): the Scientist (E2, graded High) and the third reader (R3.1) found 12.4 saying the opposite of «In breve», 4.3 and chapter 11.

## How it was handled
The problem was rewritten in «In breve», 4.3, chapter 11 and 12.4 ("the same step on `c` changes the mean age by very different factors depending on the memory: little a short one, a lot a long one"), with the out-of-interval example kept in 4.3 and marked as outside V1. Options, proposal and criterion of Q6 did not change; the Owner chose Q6 (a) on 2026-12-17 ([[2026-12-17-genome-encoding-lin7]]).

## Prevention
- Put worked examples on invented data **inside the intervals the document proposes** already at Step 7, not in a later round (Step 11 proposal P2).
- Every numerical example declares its domain (which constraint or interval it assumes), and a check verifies that its starting point satisfies the constraints (V1-V6 here) — a **domain check**, not only a computation check. A verifier who recomputes an example must also ask whether the example is admissible.
- Same family as [[2026-10-18-identity-claims-imprecise]] and [[2026-11-15-implicit-choice-stated-as-fact]]: a statement wider than the case that supports it. Method context: [[independent-verification-chain-research]].
