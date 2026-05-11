# ecuador-td-research

Research on T&D infrastructure impact on firm outcomes in Ecuador.
Dissertation outputs (LSE GY489) + IDB pitch deck.

## Structure

- `pitch/` — Beamer presentation for IDB Energy Specialist meeting
  - `src/pitch.tex` — Main LaTeX source (source of truth)
  - `figures/` — Figure files copied from dissertation output
  - `output/` — Compiled PDF (committed as release artifact)
- `dissertation/` — Dissertation tables, figures, outputs
- `pitch.tex` — Overleaf entry point (wraps pitch/src/pitch.tex)

## Workflow

GitHub is source of truth. Edit locally → push to GitHub → Overleaf pulls.
No edits in Overleaf editor.

## Overleaf

Connect via GitHub sync (personal Overleaf Premium).
Main document: `pitch.tex` (root wrapper — do NOT set to pitch/src/pitch.tex).
Compiler: XeLaTeX (required for Fira Sans via fontspec).

## Key results

T&D infrastructure impact on Ecuadorian firms (staggered DiD, 2000–2019):
- Sales: +55.8%
- Wages: +62.5%
- Value added: +56.1%
