# McKinsey Consultation Agent

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/jaybuild)

A self-contained consulting-review skill for AI agents: it turns a question about any
product, company, or market into a strategy-consulting-grade deliverable whose numbers
are **sourced and adversarially re-derived before they are shown** — a McKinsey-style
HTML deck + print PDF by default, with optional motion, interactive, A4-report,
speaker-script, and designer-spec outputs from the same data.

> Desktop research produces defensible estimates, not diligence — and the deck says so.
> Not affiliated with any consulting firm.

## What it produces

| Deliverable | Renderer | When |
|---|---|---|
| Static deck (HTML page-turner + PDF) | `scripts/deck_engine.py` | Default — ~90% of reviews |
| Motion presentation | `scripts/build_motion_deck.py` | Reader verifies numbers through an operation |
| Interactive companion | `scripts/build_interactive_deck.py` | Clickable evidence, what-if sliders |
| A4 consulting report | `scripts/build_html_report.py` | Print-first written deliverable |
| Speaker script / article | `scripts/build_speaker_script.py`, `build_html_article.py` | Podium script, reading column |
| Designer hand-off spec | `references/prompt-templates.md` | Spec written, not rendered in-house |

All decks end with a numbered source register; every load-bearing number traces to a
decision file (`_decision_*.json`) or a cited URL.

## How it works

```mermaid
flowchart LR
    A["Scope +<br/>Day-1 hypothesis"] --> B["Research →<br/>one data file"]
    B --> C["Ghost deck<br/>SCQA storyline"]
    C --> D["Render +<br/>decision pages"]
    D --> E["Adversarial<br/>re-derivation"]
    E --> F{"QC<br/>gates"}
    F -->|pass| G["Deliver<br/>HTML + PDF + sources"]
    F -->|fail| D
```

*QC failure (unclosed divs, PDF pages ≠ slides, a §0 number that doesn't trace) loops
back to rebuild — nothing ships unverified.*

## The 7-page spine (static deck)

1. **The Answer** — governing thought + 3–4 pillar conclusions, right after the cover
2. **Market Overview** — size, growth, channel, the structural shift
3. **Competitor Landscape** — Good/Better/Best ladder + profiles
4. **Product Categories** — price ladder + pain points + the subject's lineup
5. **Customer Pain Points** — sourced failure modes, each a selling-point opening
6. **Opportunities** — pains → product direction
7. **The Solution** — positioning, pricing/packaging, decision pages + thesis

Reading only the headlines must persuade — and every deck ends with a numbered source register.

## Repository structure

```
mckinsey-consulting-agent/
├── SKILL.md          # the whole pipeline as agent instructions — start here
├── references/       # 24 docs: methodology, design system, QC, interaction rules…
├── scripts/          # deck_engine.py (canonical static engine) + all renderers
│   └── runtime/      # CSS/JS for motion + interactive builds
└── templates/        # 6 deck archetypes, report starters, reference layouts
```

- `SKILL.md` is the entry point an AI agent reads; it points into `references/` per phase.
- `scripts/deck_engine.py` is the canonical engine: one file, Python 3 standard library
  only. Projects copy it; fixes land back here, never in a project fork.
- Renderers have no API keys and no network calls.

## Using it with an AI agent

1. Give the agent this folder (clone it into your agent's skills/workspace directory).
2. Ask: *"Run a consultation review of `<product/company/market>` with verified
   numbers, a competitive landscape, bottom-up sizing and a 3-scenario business case."*
3. The agent runs the pipeline above and delivers HTML + PDF with a source register.

## Running pieces standalone

```bash
# scaffold one of 6 deck archetypes and fill it with real data
python3 scripts/scaffold_deck.py --list
python3 scripts/build_html_deck.py --manifest templates/decks/market-entry/deck.json -o deck.html

# static engine: copy into your project, compose build(), render
cp scripts/deck_engine.py .
python3 deck_engine.py

# PDF export (headless Chrome) — or scripts/export_pdf.py --browser /path/to/chrome
google-chrome --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=Deck.pdf Deck.html

# A4 report from Markdown
python3 scripts/build_html_report.py my-report.md -o my-report.html --lang en
```

Requirements: Python 3 (stdlib only) · Google Chrome/Chromium for PDF export ·
Node + `docx`/`sharp` only for the optional Word briefing builder.

## Non-negotiables

- Answer first (Pyramid Principle); every headline is a full-sentence conclusion.
- **No invented facts** — an unsourced, unverified number does not ship.
- Top-down market numbers may check bottom-up sizing, never replace it.
- Flat design, minimal cover, charts beside their analysis, uniform table rows —
  fill pages by composition, never by stretching.
- Every exhibit ends in READ / SO WHAT; interactive scenes must improve verification.
- Self-verify by rendering the PDF, never by trusting a browser tab.

Full rules: [`SKILL.md`](SKILL.md) and [`references/methodology.md`](references/methodology.md),
[`references/design-system.md`](references/design-system.md), [`references/qc-checklist.md`](references/qc-checklist.md).

---

[![Support JayBuild on Ko-fi](assets/kofi-banner.jpg)](https://ko-fi.com/jaybuild)
