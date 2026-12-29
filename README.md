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
The following explicit assumptions are recorded for Iteration 1 (mirrored from [`specs/001-personal-card-site/spec.md`](specs/001-personal-card-site/spec.md)):
- **A-01**: All user-visible text is written in Russian.
- **A-02**: Site header title is `kutsenkoda_v5`.
- **A-03**: The website runs locally for single-user evaluation in a web browser (launched via `python main.py` at `http://localhost:5000`).
- **A-04**: `Обо мне` displays student-approved public details (`Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, `@pres_Kosti`), confirmed sufficient by the customer (Issue #5).
- **A-05**: `Стихотворение` includes the `Стихотворение` section heading above the excerpt (Issue #4) and renders the exact Variant 5 Pushkin fragment verbatim below it (all breaks, spacing, leading comma, and `..`), with no author caption or poem title inside or above the excerpt block.
- **A-06**: `Таблица` displays visible borders and clear spacing for all 9 numbered cells (`1`–`9`) and their Variant 5 spans.
- **A-07**: Site works completely offline without external internet dependencies.
- **A-08**: The `Главная` welcome greeting is written by the student (Issue #4) as a concise Russian introduction to the personal card website.
- **A-09**: Unknown addresses return a Russian 404 error page with a link to Home (Issue #5); active page is indicated both by highlighted menu styling and by the current page name in the browser tab title and section heading.

## Traceability Matrix
Planned tasks live in [`specs/001-personal-card-site/tasks.md`](specs/001-personal-card-site/tasks.md); planned acceptance tests live in [`specs/001-personal-card-site/quickstart.md`](specs/001-personal-card-site/quickstart.md) (implemented in `tests/test_iteration1.py` after KT-1 approval).

| Requirement | Iteration | Planned Tasks | Planned Tests | Status |
|---|---|---|---|---|
| FR-01 | 1 | [T-01](specs/001-personal-card-site/tasks.md), [T-02](specs/001-personal-card-site/tasks.md), [T-03](specs/001-personal-card-site/tasks.md), [T-04](specs/001-personal-card-site/tasks.md), [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_01_1_site_title_on_all_pages`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-02 | 1 | [T-01](specs/001-personal-card-site/tasks.md), [T-02](specs/001-personal-card-site/tasks.md), [T-03](specs/001-personal-card-site/tasks.md), [T-04](specs/001-personal-card-site/tasks.md), [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_02_1_navigation_menu_order`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-03 | 1 | [T-01](specs/001-personal-card-site/tasks.md), [T-02](specs/001-personal-card-site/tasks.md), [T-03](specs/001-personal-card-site/tasks.md), [T-04](specs/001-personal-card-site/tasks.md), [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_03_1_active_menu_item_and_title`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-04 | 1 | [T-02](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_04_1_home_page_greeting`](specs/001-personal-card-site/quickstart.md), [`test_sc_003_startup_within_5_seconds`](specs/001-personal-card-site/quickstart.md), [`test_sc_003_offline_no_external_assets`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-05 | 1 | [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_05_1_navigation_links_reachable`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-06 | 1 | [T-03](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_06_1_poem_exact_variant5_rendering`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-07 | 1 | [T-04](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_07_1_table_exact_variant5_geometry`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-08 | 1 | [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_08_1_about_page_owner_and_contacts`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-09 | 1 | [T-06](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_09_1_unknown_route_returns_404_with_home_link`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-10 | 1 | [T-07](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_10_1_unsupported_write_methods_return_405`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-11 | 1 | [T-07](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_11_1_unknown_query_params_ignored`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-12 | 1 | [T-07](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_12_1_trailing_slash_routes_resolve`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
| FR-13 | 1 | [T-01](specs/001-personal-card-site/tasks.md), [T-02](specs/001-personal-card-site/tasks.md), [T-03](specs/001-personal-card-site/tasks.md), [T-04](specs/001-personal-card-site/tasks.md), [T-05](specs/001-personal-card-site/tasks.md), [T-08](specs/001-personal-card-site/tasks.md) | [`test_ac_13_1_responsive_layout_styles`](specs/001-personal-card-site/quickstart.md) | Planned (pending KT-1) |
