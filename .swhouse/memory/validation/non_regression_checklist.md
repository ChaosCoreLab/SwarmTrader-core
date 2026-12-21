# Non-Regression Checklist

last_updated: 2026-12-21 (cycle 013)
owner: U422756 (VALIDATOR role not configured; Owner acts as validator)

Constitution Article 25. Commands are written as `npm …` (Linux, macOS, Windows `cmd`); in Windows PowerShell use `npm.cmd`. Type-A items must pass before the Arbiter may issue ACCEPTED for any cycle touching the listed modules. The list only grows; duplicates are merged.

| ID | Type | Modules | Check | Pass criterion | Since |
|----|------|---------|-------|----------------|-------|
| NRC-A01 | A | `src/engine/*`, `src/vendor/consilium/*` | `npm test` | 0 failures; genome adapter equals upstream `Individual.fromJSON`; full ENI replay 2,517 bars, FitnessValidator valid, deterministic trace; `validateSnapshot` rejects tampered, empty and wrong-cutoff snapshots | cycle 001 (validator tests cycle 005) |
| NRC-A02 | A | `src/engine/*`, `src/vendor/consilium/*`, `src/data/eni-ohlcv.json` | `npm test` (`tests/golden.test.js`) | Golden test executed (not skipped) and equal frame-by-frame to the upstream `Life.cycle()` trace | cycle 001 |
| NRC-A03 | A | `src/main.js`, `src/style.css`, `index.html`, `src/engine/*` | `npm run test:e2e` | 10/10 pass (desktop + 390 px): load and hash, step equals engine frame, reset, replay ledger equals broker operations, overlays, no overflow, no console errors | cycle 001 (tamper case moved to unit tests in cycle 005) |
| NRC-A04 | A | `src/engine/simulationController.js`, `src/main.js` | `npm test` (positionOpen test) and `npm run test:e2e` (replay test) | `frame.positionOpen` equals shares held per ledger on all 2,517 frames; the "Posizione" label shows "Aperta" inside an `isHolding()` gap | cycle 002 |
| NRC-A05 | A | `archimate/**`, `scripts/gen-archimate.mjs`, `docs/architecture/use-case-*.md`, `_includes/use-cases/*` | `npm run archimate:check` and `npm test` (`tests/archimate.test.js`) | Model valid (no isolated element, every layer linked to the one above, known types and ids, relations in the `from` file, no stale `tech` path); generated files up to date; no software-house roles or code helpers in the ENI model | cycle 007 |
| NRC-A06 | A | `src/engine/strategy.js`, `src/engine/fsmStrategy.js`, `src/engine/fixedGenomeGA.js`, `src/engine/simulationController.js`, `src/engine/fitnessValidator.js` | `npm test` (`tests/strategy.test.js`) | The strategy contract holds: the FSM genome passes through it unchanged and a non-FSM test strategy replays ENI with a valid, deterministic trace | cycle 009 |
| NRC-H01 | H | UI as a whole | Human session, see procedure below | Owner confirms each point; outcome recorded in the cycle file | cycle 001 — ✅ VERIFIED 2026-09-29 (cycles 001, 002) |
| NRC-H02 | H | `archimate/**` (any model content change) | Owner model walkthrough, see procedure below | Owner confirms every cell of the published model; outcome recorded in the cycle file | cycle 007 — ✅ VERIFIED 2026-10-11 (cycle 007) |
| NRC-H03 | H | `docs/architecture/genome-forms-review.md`, `docs/architecture/genome-forms-guide.md`, `docs/architecture/genome-indicators-catalog.md`, `docs/architecture/genome-encoding.md`, `docs/architecture/genome-decision-rule.md` (page-local style) | After merge to `main`, open the published pages at 1280 and 390 px | Tables scroll inside their box, no horizontal page scroll, style block not shown as text, menu entries present; for the encoding document also pseudocode and canonical-text blocks shown whole and the G1 hash `29ae884b…0a0d` present in «In breve» and 7.3, and in-page links `](#…)` landing on their headings (GFM ids, leading digits kept); for the decision-rule document also the menu entry after the encoding document, no `{{`/`{%` in the served page, the wide tables of 9.4, 11.11 and 11.13 scrolling inside their box at 390 px, code blocks shown whole, and the links to the encoding page (`#6-le-simmetrie`, `#8-dipendenze-da-r4`, section 10.2) landing on their headings; executor confirms each point; outcome in the cycle file | cycle 010 — ✅ VERIFIED 2026-10-18 (cycle 010; github-pages target of cycle 009 verified in the same session); catalog added cycle 011 - VERIFIED 2026-11-14 (cycle 011); encoding document added cycle 012 - ✅ VERIFIED 2026-12-20 (cycle 012; Pages build green after merge of PR #24, NRC-H03 passed at 1280 and 390 px); decision-rule document added cycle 013 - PENDING_HUMAN (after merge to `main`: `curl` of the page → 200, then the checks above) |

## NRC-H01 — Human UI validation procedure

1. `npm run dev`, open `http://127.0.0.1:5173/` in a desktop browser.
2. Header shows "Dati pronti", 2.517 barre, last date 28 set 2026, SHA-256 prefix in the footer.
3. Avvia replay at the fastest speed; the chart grows bar by bar, IIR lines follow price, BUY/SELL/TP/SL markers appear on the bars where the ledger lists them.
4. Pause, toggle Stati: the background colouring matches the state chip; toggle IIR off and on.
5. Spot-check two ledger rows against the chart (date, side, price) and the inspector (Posizione, cash, total value): "Posizione" is "Aperta" whenever the position value is above zero.
6. Run to the end: state "Replay completato", validation reported valid, no error banner.
7. Reset, then repeat step 3 briefly at a ≤480 px window: controls usable, no horizontal scroll, text readable.
8. Record verdict (pass / issues found) and any observation in the current cycle file.

## NRC-H02 — Owner model walkthrough

Applies to every cycle that changes model content. It checks content, not appearance (`software-house-ai/protocols/archimate-modeling.md` Rule 6).

1. Open the use-case page (or `npm run archimate:watch` locally).
2. For each row (Motivation, Business, Application, Technology) and each column, confirm: every element belongs to the product (not to the organization that builds it), is significant to a stakeholder, and has the right type.
3. Hover each element: its arrows connect it to the right neighbours, including the layer above.
4. Click a sample of elements: the role and technology text is correct and current.
5. Note every disagreement as "<aspect, layer>: observation", as in `human-interaction/02-human-feedback-of-archimate-doc.md`.
6. Record verdict (pass / issues found) in the cycle file. Issues found → the cycle cannot be ACCEPTED.
