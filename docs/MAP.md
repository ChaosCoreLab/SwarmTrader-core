---
title: "Documentation Map"
layout: doc
last_verified: 2026-12-17
---

# Documentation Map

last_verified: 2026-12-17

| File | Domain | One-line topic | Last verified |
|------|--------|----------------|--------------|
| architecture/simulator-overview.md | architecture | Browser simulator components, strategy contract, data flow, and replay state | 2026-10-12 |
| architecture/genome-forms-review.md | architecture | Italian compact review of alternative genome forms against the strategy contract (cycle 010, issue #5) | 2026-10-18 |
| architecture/genome-forms-guide.md | architecture | Italian extended guide to genome forms with worked examples per approach; linear score chosen (cycle 010, issue #5) | 2026-10-18 |
| architecture/genome-indicators-catalog.md | architecture | Italian catalog of streaming indicators for the linear-score genome: formulas, state, warm-up, scale and redundancy; 7 inputs chosen by Luca (cycle 011, issue #6) | 2026-11-09 |
| architecture/genome-encoding.md | architecture | Italian specification of the linear-score genome encoding: 15 genes, constraints, crossover and mutation, symmetries, canonical form and hash, with worked examples; Q1-Q11 chosen by Luca and Simone (cycle 012, issue #7) | 2026-12-17 |
| architecture/use-case-eni-replay.md | architecture | ENI replay use case; interactive ArchiMate diagram and matrix generated from `archimate/eni-replay/` | 2026-10-11 |
| decisions/ADR-001-static-snapshot.md | decisions | Why the PoC uses a static OHLCV snapshot and no runtime backend; Consilium engine v1 choice | 2026-09-29 |
| decisions/ADR-002-archimate-structured-source.md | decisions | ArchiMate as a structured source with generated views (layout superseded by ADR-005) | 2026-10-05 |
| decisions/ADR-003-github-pages-rendering.md | decisions | GitHub Pages hosting, Jekyll native, app under /app/ | 2026-09-29 |
| decisions/ADR-004-stakeholder-docs-ui.md | decisions | Stakeholder-grade Jekyll UI: custom layouts, value-frame landing, Mermaid CDN (item 4 superseded) | 2026-10-05 |
| decisions/ADR-005-archimate-per-layer-source.md | decisions | ArchiMate source in one file per layer, automated model checks, edit links and live preview | 2026-10-05 |
| operations/development.md | operations | Platforms (Windows/Linux/macOS), agent instance selection, install, build, unit/golden/e2e tests, update ENI data, run the PoC, edit and check ArchiMate, GitHub Pages | 2026-10-12 |

## Structured sources (outside `docs/`)

| Path | Role | Last verified |
|------|------|---------------|
| `archimate/_vocabulary.md` | Allowed ArchiMate element and relation types | 2026-10-05 |
| `archimate/eni-replay/*layer.md` | ENI replay model, one file per layer (Motivation, Business, Application, Technology) | 2026-10-11 |
| `scripts/gen-archimate.mjs` | Checks the model and generates the diagram fragment, the PlantUML block and the matrix; `--check` fails on errors or stale outputs | 2026-10-05 |
| `scripts/archimate-watch.mjs` | Local live preview while editing the model | 2026-10-05 |
| `_layouts/`, `_includes/`, `assets/` | Jekyll layout system and assets for the Pages UI (see ADR-004, ADR-005) | 2026-10-05 |
| `.swhouse/instance.yaml`, `.swhouse/instances/` | Default agent instance and alternative profiles; selected per machine by the untracked `.swhouse/instance.local.yaml` (see operations/development.md) | 2026-10-12 |
| `CLAUDE.md`, `.claude/skills/`, `.github/copilot-instructions.md` | Agent adapters for Claude Code and Copilot; same framework rules, changed together | 2026-10-12 |
