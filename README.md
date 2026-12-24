# SDD Website (Variant 5)

Educational web application built with Python (Flask + SQLite) following the **Spec-Driven Development (SDD)** methodology across three iterations.

## Variant
- **Variant**: `N = 5`

## Tech Stack & Tools
- **Language & Framework**: Python 3.12+, Flask
- **Database** (from Iteration 3): SQLite (`database.db`) via `sqlite3`
- **Testing**: `pytest` (Flask test client + temporary database copy)
- **SDD Framework**: GitHub Spec Kit (`v1.5.0`)
- **AI Assistant**: Antigravity (configured via `AGENTS.md` and `.github/skills/`)

## Project Structure
- `main.py` — Flask application entry point (added in Iteration 1 implementation)
- `templates/` — HTML / Jinja2 templates (added in Iteration 1 implementation)
- `static/` — CSS stylesheets (added in Iteration 1 implementation)
- `.specify/` — GitHub Spec Kit templates, scripts, and project constitution (`.specify/memory/constitution.md`)
- `specs/` — Feature specifications, plans, and tasks (created per iteration)
- `tests/` — Automated `pytest` test suite (added in Iteration 1 implementation)
- `AGENTS.md` — Project rules for the AI agent
- `README.md` — Run instructions, tools, assumptions, and traceability matrix

## Running the Application
```bash
python main.py
```
The site will be available at `http://localhost:5000`.

## Running Tests
```bash
pytest
```

## Explicit Assumptions
The following explicit assumptions are recorded for Iteration 1 (mirrored from `specs/001-personal-card-site/spec.md`):
- **A-01**: All user-visible text is written in Russian.
- **A-02**: Site header title is `kutsenkoda_v5`.
- **A-03**: Site runs locally with a single command (`python main.py` at `http://localhost:5000`).
- **A-04**: `Обо мне` displays student-approved public details (`Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, `@pres_Kosti`).
- **A-05**: `Стихотворение` renders only the exact Variant 5 Pushkin fragment verbatim (all breaks, spacing, leading comma, and `..`), with no author caption or extra title.
- **A-06**: `Таблица` displays visible borders and clear spacing for all 9 numbered cells (`1`–`9`) and their Variant 5 spans.
- **A-07**: Site works completely offline without external resources.
- **A-08**: Header and menu are self-contained per page in Iteration 1 (shared layout deferred to Iteration 2).
- **A-09**: Unknown addresses return a Russian 404 page with a link to Home; active page is indicated both by highlighted menu styling and by the current page name in the browser tab title and heading.

## Traceability Matrix
| Requirement | Iteration | Tasks | Tests | Status |
|---|---|---|---|---|
| FR-01 | 1 | — | — | Draft spec (pending KT-1) |
| FR-02 | 1 | — | — | Draft spec (pending KT-1) |
| FR-03 | 1 | — | — | Draft spec (pending KT-1) |
| FR-04 | 1 | — | — | Draft spec (pending KT-1) |
| FR-05 | 1 | — | — | Draft spec (pending KT-1) |
| FR-06 | 1 | — | — | Draft spec (pending KT-1) |
| FR-07 | 1 | — | — | Draft spec (pending KT-1) |
| FR-08 | 1 | — | — | Draft spec (pending KT-1) |
| FR-09 | 1 | — | — | Draft spec (pending KT-1) |
| FR-10 | 1 | — | — | Draft spec (pending KT-1) |
| FR-11 | 1 | — | — | Draft spec (pending KT-1) |
| FR-12 | 1 | — | — | Draft spec (pending KT-1) |
