# SDD Website (Variant 5)

Educational web application built with Python (Flask + SQLite) following the **Spec-Driven Development (SDD)** methodology across three iterations.

## Variant
- **Variant**: `N = 5`

## Tech Stack & Tools
- **Language & Framework**: Python 3.12+, Flask
- **Database** (from Iteration 3): SQLite (`database.db`) via `sqlite3`
- **Testing**: `pytest` (Flask test client + temporary database copy)
- **SDD Framework**: GitHub Spec Kit (`v1.5.0`)
- **AI Assistant**: Zed AI Coding Agent (configured via `AGENTS.md` and `.github/skills/`)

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
*No feature-level assumptions recorded yet. Assumptions will be added once `spec.md` is created and clarified.*

## Traceability Matrix
| Requirement | Iteration | Tasks | Tests | Status |
|---|---|---|---|---|
| — | — | — | — | Pending Iteration 1 specification |
