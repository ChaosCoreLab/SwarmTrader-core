---
date: 2026-11-15
cycle: 012
title: Internal anchors broken on the published site because the link check used a non-GFM slug rule
severity: medium
logged_at: Step 12 (Librarian pass at close, proposal P7 of Step 11; from the cycle file, third readability round)
---

## What happened
The author's check `ref/check-doc.mjs` (cycle 012, `/home/luca/Workspace/swarmtrader-r3-work/`) rebuilt heading ids with kramdown's default rule, which **drops leading digits**. The site renders with kramdown on **GFM input**, which **keeps leading digits** and drops dots and other punctuation (`1.1 La barra…` → `id="11-la-barra-e-i-suoi-cinque-numeri"` on the published catalog page). The check passed while two links already in `docs/architecture/genome-encoding.md` were broken on the site: `#domande-per-luca` (12 occurrences, real id `#11-domande-per-luca`) and `#sigle` (real id `#15-sigle`). Found on 2026-11-15 only by comparing with the ids of the published catalog page, not by any check. Same family in the same cycle: the table check that accepted the truncated table of 12.4 (E1). A third implementation of the slug rule exists in the shared page builder (`artifact/build.py`, Python-Markdown `slugify`): consistent today, but another copy of the same rule.

## How it was handled
`check-doc.mjs` switched to the GFM rule; the two links were corrected; the Scientist rechecked independently (`verify/links12.py`, 50/50 links resolved, then 28/28 and 34/34 after the rewrite). Rendering on the real Jekyll build stays PENDING_HUMAN (NRC-H03) because Ruby/Jekyll are not installed on the workstation.

## Prevention
- Check rendering rules (anchors, tables) **on the real renderer**: the published page, or a Jekyll build of the branch in CI, never a rule reimplemented by the author (Step 11 proposal P3).
- Until such a check exists, use the GFM rule written in [[jekyll-stakeholder-docs]] and confirm one known id against a published page.
- Related: [[approximate-jekyll-render-without-ruby]] (the approximation does not reproduce kramdown's ids).
