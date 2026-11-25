# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project Goal

German Slidev presentation for the **Aufsichtsratssitzung (supervisory board meeting) of Unternehmen 1 (U1)** in the
TOPSIM business simulation *Mastering Global Expansion* (module Unternehmensführung, Prof. Dr. Martin Schreiber,
FH Münster, WiSe 2026/27). Date: 01.12.2026, 20 minutes, **as of period 3** – results of later periods are out of scope.

Group: Mathis Arends, Leon Licher, Daniel Fischer, Matteo Krandick.

Required chapters: Ziele → Strategien → Ergebnisse → Zusammenfassung → Ausblick (see `docs/AUFGABE.md`).

## Files

- `slides.md` – the deck (cover, team, agenda, 11 content slides, closing, appendix).
- `VORTRAG.md` – speaker split, timing and Q&A preparation.
- `docs/GLIEDERUNG.md` – agreed outline and speaker split (source of truth for structure).
- `docs/KENNZAHLEN.md` – all figures extracted from the TOPSIM reports, with report section (TNBxx) references.
- `docs/AUFGABE.md` – assignment, grading criteria and game mechanics from the introduction slides.
- `docs/COMPONENT_API.md` – available layouts/components; use these before writing new ones.
- `quellen/` – local TOPSIM reports and lecture slides (git-ignored; do not commit). `quellen/text/` holds text extracts.
  - `Sammelbericht_P3_U1.pdf` is the main source. `Sammelbericht_P0_U1.pdf` is the start state.
  - `quellen/testrunden/` contains reports from the **two test rounds** – never use them as real game data.

## Rules

- Write slide text in German. Every figure must match `docs/KENNZAHLEN.md` / the P3 report; cite the report section in a footnote or speaker note.
- Real P1/P2 values exist only as time series in the P3 report; do not take them from the test-round reports.
- Preserve the frontmatter schema (`presentationInfo`, authors, chapters); layouts depend on it.
- Validate with `npm run build` after content changes and `npm run lint` after component changes.
  For a visual check: `npx slidev export --format png --output <dir>`.
