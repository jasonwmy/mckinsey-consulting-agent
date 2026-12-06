---
name: McKinsey Consultation Agent
description: >
  One-folder consulting-review pipeline: Day-1 hypothesis -> web research into one
  sourced data file -> ghost-deck storyline -> three adversarially verified decision
  pages (bottom-up TAM/SAM/SOM, unit economics, 3-scenario business case) -> single
  engine render -> QC gates -> HTML + PDF, with a strategy-consulting visualization
  layer for motion, interactive, A4-report, speaker-script and designer-spec outputs.
  Use for "consultation review", consulting-grade market research, business-case
  decks, competitive landscape reviews, or any deliverable whose numbers must be
  sourced and re-derived before they are shown.
example-prompt: >
  Build a McKinsey-grade consultation review of <product/company/market> with
  verified numbers, a competitive landscape, bottom-up sizing and a 3-scenario
  business case. Static deck by default; interactive/motion only if asked.
---

# McKinsey Consultation Agent

Produce an argument document that survives challenge, not a pretty deck. This skill is
self-contained: the instructions below are the whole pipeline; the files it points to are
in this same folder. Read `references/` files as you reach each phase — not all at once.

## File map

- `references/methodology.md` — research rules: TAM/SAM/SOM bottom-up, Good/Better/Best,
  competitor profiling, pain points, unit economics, business case, the source bar
- `references/design-system.md` — locked visual contract (tokens, page types, layout laws)
  for the static engine
- `references/qc-checklist.md` — mandatory self-verify pass before delivery
- `references/image-handoff.md` — template for handing cover/product images to an image generator
- `references/deck-engine-style.md` — engine usage detail + style laws behind `deck_engine.py`
- `references/visualization-patterns.md`, `style-system.md`, `document-type-profiles.md`,
  `prompt-templates.md`, `quality-rubric.md` — pattern selection, visual system, document
  profiles, spec templates and scoring for the visualization layer
- `references/motion-story.md`, `interaction-selection.md`, `interactive-scene-schema.md`,
  `interactive-accessibility.md`, `presenter-operation.md` — motion/interactive builds
- `scripts/deck_engine.py` — **canonical static-deck engine** (single file, stdlib only)
- `scripts/` — visualization renderers: `scaffold_deck.py`, `build_html_deck.py`,
  `build_motion_deck.py`, `build_interactive_deck.py`, `build_html_report.py`,
  `build_html_article.py`, `build_speaker_script.py`, `render_slide_spec.py`,
  `export_pdf.py`, `audit_interactive_deck.py`, `deck_core.py` + `_interactive_*` modules,
  `runtime/` CSS/JS
- `templates/decks/` — 6 ready deck archetypes; `templates/reports/` — report starters;
  `templates/reference-layouts/` — worked reference reproductions

## Choose the deliverable first (with the user, or by default)

- **Static deck (default)** — HTML page-turner + print PDF via `deck_engine.py`. Covers ~90% of reviews.
- **Motion presentation** — reader enters from an overview, presses the exhibit or its main
  number to open a source-bearing drawer, verifies through an operation. Read
  `references/motion-story.md`, author a small `motion.json`, then:
  `python3 scripts/build_motion_deck.py --manifest motion.json -o deck.motion.html`
  (add `--static` for the reading twin).
- **Interactive companion** — an explicit request for clickable evidence / what-if sliders /
  drill-down: build the static deck first, then from the same manifest
  `python3 scripts/build_interactive_deck.py --manifest my-deck/deck.json -o deck.interactive.html`.
  Gate every added scene through `references/interaction-selection.md`; validate with
  `scripts/audit_interactive_deck.py`. The interactive artifact never replaces the static/print baseline.
- **A4 consulting report** — Markdown in, browser-ready print-A4 HTML out:
  `python3 scripts/build_html_report.py my-report.md -o my-report.html --lang en`
  (profiles in `references/document-type-profiles.md`; starters in `templates/reports/`).
- **Speaker script / article** — add a `notes` field to deck slides, then
  `build_speaker_script.py` (print-first podium script) or `build_html_article.py` (680px reading column).
- **Designer hand-off** — write the spec/prompt with `references/prompt-templates.md`;
  do not render in-house.

## Pipeline (run in order)

### Phase 0 — Scope + Day-1 hypothesis
Fix the strategic question, geography, entity, deliverable. Write a one-paragraph draft
answer ("we believe X because A/B/C") *before* researching. It steers the research (go
deep only on branches that confirm or kill it) and exists to be **falsified, not
defended** — revise it when evidence disagrees, and say so in the deck.

### Phase 1 — Research → one data file `<name>-data.json`
Every number carries `sourceUrl` + capture date. Source bar (full rules in
`references/methodology.md`): prices from the vendor's own page only (T1); market sizes
from named research (T2), aggregators only alongside the original; pains quoted verbatim
with venue + URL; load-bearing inputs double-sourced or labeled "judgment call"; floor
≥ 1.5 unique URLs per content page with ≥ 50% T1+T2; zero padding URLs.

### Phase 2 — Ghost deck
Headline-only outline before any layout: every headline is a full-sentence action title;
read top-to-bottom it must form one persuasive essay (SCQA). Cut or merge weak pages now.
Draft the §0 governing thought + 3–4 pillar conclusions here.

### Phase 3 — Render + verify decisions
**Static deck:** copy `scripts/deck_engine.py` into the project (one engine — fixes go
back to this skill's copy, never a per-project fork), point it at the data file, set
`BRAND`, compose the `build()` (engine ships the renderers + example build). Build the
three decision pages — bottom-up TAM/SAM/SOM, unit economics (landed COGS / CAC-payback /
adoption→conversion per archetype), business case (investment, 3 scenarios, payback) —
persist each as `_decision_<id>.json`, then **adversarially re-derive every number**:
recompute each chain, kill optimistic conversion/margin/payback, correct stale fees and
rates, name the competitor response in the conservative case. Log what verification changed.
After every build: `div diff` must be 0 (unclosed div breaks pagination):
`python3 -c "h=open('<Name>-Deck.html').read();print('div diff:',h.count('<div')-h.count('</div>'))"`

**Visualization-layer decks:** scaffold or author specs instead of the engine —
`python3 scripts/scaffold_deck.py --list` (6 archetypes), copy, fill real data into
`specs/*.json` keeping pattern shapes, then `build_html_deck.py`. Twenty-two patterns
render to SVG via `render_slide_spec.py` (16:9; `cover`/`section_divider`/`end_cover`
full-bleed navy); other patterns are spec-only — never imply a spec-only pattern will render.

### Phase 4 — Images (optional)
List what's missing (cover hero, product cutouts, dividers), write the handoff with
`references/image-handoff.md`, wire returned PNGs in. Clean cutout on pure white,
`mix-blend-mode:multiply`, italic caption; cover/divider images are the only ones on navy.

### Phase 5 — QC (mandatory, self-run)
Run `references/qc-checklist.md` end to end; for visualization decks also score against
`references/quality-rubric.md` (inspect every rendered page at viewing size — a contact
sheet is not completion; numeric assertions need proportional visual evidence: bars for
magnitude, full model line + gate for a threshold, contributions for an additive score).
Programmatically: `div diff: 0`; export PDF (headless Chrome or `scripts/export_pdf.py`),
render every page, eyeball overlap / mid-word truncation / >30% whitespace / unblended
images — fill by composition (`extra=` blocks, uniform row heights), never stretching.
Verify the source register count; reconcile §0 numbers against the verified decision
pages; re-run the headline read-through (page edits during build break the essay).

### Phase 6 — Deliver
HTML + PDF, sources register last, judgment calls labeled on the decision pages.

## The 7-page spine (static deck, always)

0. **The Answer** — one `answer_slide()` right after the cover: governing thought (the
   full recommendation in one sentence) + 3–4 pillar conclusions with key numbers.
1. **Market Overview** — size, growth, channel, the structural shift
2. **Brand/Competitor Landscape** — Good/Better/Best ladder + profiles
3. **Product Categories** — price ladder + pain points + the subject's lineup
4. **Customer Pain Points** — sourced failure modes, each a selling-point opening
5. **Opportunities** — pains → product direction
6. **The Solution** — positioning, pricing/packaging, **decision pages** + thesis

End with a full source register (every URL, numbered). Adapt section names to the
subject; never drop the Answer-first spine or the decision pages.

## Hard laws (never violate)

- Answer first (Pyramid Principle); every headline a full-sentence conclusion; every
  exhibit ends in READ / SO WHAT; one proposition per headline, never claims joined by "and".
- No invented facts: if a number has no source or a verified derivation, it does not ship.
  Mark uncertain/missing data explicitly in Data and assumptions; never invent client
  names, benchmarks, or citations.
- Honest scope statement: desktop research = defensible estimates, not diligence; say so in the deck.
- Top-down market numbers may only check bottom-up results, never replace them.
- Charts ride beside their analysis; ≥ 4 load-bearing charts, centered titles; flat design
  (no shadows/bevels outside navy cover/divider); no eyebrow/kicker labels; ultra-minimal
  cover; notes pinned to a uniform bottom position; nothing overlaps the footer.
- Fill by composition, not stretching (<30% whitespace); `clipw()` for truncation, never raw slicing.
- Prose pages use "bold theme + flowing paragraph", not terse bullets; high density with clear hierarchy.
- White content slides, black text, single navy accent `#15296B`, grey hierarchy; navy
  full-bleed only for cover/divider/end. Executive theme (sans-serif) by default; 26px
  body / 22px exhibit labels on 1280×720 — cut words or split the slide, never shrink type.
- Interactive/motion: an interaction must improve verification, insight or action; carry
  the same source bar into every exhibit; one primary operation per page.
- Not affiliated with any consulting firm; use "strategy consulting" category language.
- Self-verify by rendering the PDF, not by trusting a browser tab.

## Verify success

- `div diff: 0`; PDF page count == slide count.
- Every §0 number traces to a `_decision_*.json` row or a numbered source.
- Reading only the headlines persuades without the body text (SCQA arc intact).
- §0 + thesis page passes the elevator test: sells the recommendation in 30 seconds standalone.
- At least one number is an ugly, honest one — if everything flatters, redo the verification.

## Environment notes

Renderers are Python 3 standard-library only (no API key, no network). PDF export needs
Google Chrome/Chromium (or `export_pdf.py --browser /path`). `build_briefing_docx.cjs`
(editable A4 Word briefs) needs Node packages `docx` + `sharp`.
