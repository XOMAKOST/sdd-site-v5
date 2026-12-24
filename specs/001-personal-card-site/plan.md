# Implementation Plan (Draft): Personal Card Website (Iteration 1, Variant 5)

**Branch**: `main` | **Date**: 2026-12-24 | **Spec**: [spec.md](spec.md)  
**Status**: Draft (Pending KT-1 Instructor Approval of `spec.md` & User Review)

**Input**: Feature specification from `specs/001-personal-card-site/spec.md`

## Summary

Deliver a static, offline-capable four-page personal card website (`kutsenkoda_v5`, Variant `N = 5`) using Python 3.12+ and Flask (`main.py` at repository root, plain static HTML files in `templates/`, CSS in `static/`). Iteration 1 intentionally uses self-contained plain HTML files without Jinja2 inheritance (per `.specify/memory/constitution.md`, shared base layout is deferred to Iteration 2). Automated verification uses `pytest` with Flask's `app.test_client()` covering every functional and undesirable-behavior acceptance criterion (`AC-01.1`–`AC-12.1`).

> **Gate Notice (KT-1)**: Per `.specify/memory/constitution.md`, NO implementation code (`main.py`, `templates/*.html`, `static/*.css`) or active test execution commits may precede instructor approval of `spec.md` at **KT-1**. This document and its companion design/test drafts are planning artifacts only.

## Technical Context

**Language/Version**: Python 3.12+ (environment verified: Python 3.13.17)  
**Primary Dependencies**: Flask (web server and static/HTML routing), `pytest` (automated acceptance testing)  
**Storage**: N/A in Iteration 1 (all content is static informational HTML; SQLite `database.db` is deferred to Iteration 3)  
**Testing**: `pytest` executed from repository root against Flask `app.test_client()` (no database required in Iteration 1)  
**Target Platform**: Localhost (`http://localhost:5000`) via `python main.py` on Windows/Linux/macOS  
**Project Type**: Web application (multi-page static informational Flask site)  
**Performance Goals**: Instant local response (< 50 ms per page request), site ready in < 5 seconds after `python main.py` (`SC-003`)  
**Constraints**:
- Plain HTML files in `templates/` without Jinja2 template inheritance (`{% extends %}` / `{% include %}` prohibited in Iteration 1)
- Stylesheets in `static/` only; zero external network resources, fonts, scripts, or frameworks (`A-07`)
- UTF-8 encoding throughout for Cyrillic text and exact Variant 5 punctuation (`..`, leading comma)
- No secrets, credentials, or frontend JS frameworks (React, Vue, etc.)
**Scale/Scope**: 4 main informational pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`) + 1 custom Russian 404 page (`templates/404.html`), 1 stylesheet (`static/style.css`), 12 functional requirements (`FR-01`–`FR-12`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Constitution Rule | Status | Notes |
|---|---|---|
| I. Spec as Source of Truth (`spec.md` free of tech choices) | PASS | Tech choices reside in `plan.md`; `spec.md` remains technology-agnostic |
| II. Human-in-the-Loop & Clarifications (`S-01`–`S-05`, 2+ `question` Issues) | PENDING KT-1 | `S-01`–`S-05` resolved; Issues [#4](https://github.com/XOMAKOST/sdd-site-v5/issues/4) and [#5](https://github.com/XOMAKOST/sdd-site-v5/issues/5) (`question`) filed and awaiting customer reply / KT-1 approval |
| III. Traceability & Test-First (`FR-xx` → `T-yy` → commit → `test_ac_xx_y_...`) | PASS (Planned) | All 12 `AC-xx.y` mapped to `test_ac_xx_y_...` in [quickstart.md](quickstart.md) |
| IV. Task Isolation & Session Discipline | PASS (Planned) | Will decompose into vertical slices in `tasks.md` after plan approval |
| V. Language & Artifact Separation | PASS | Chat in Russian; SDD docs in English; Git commits in Russian |
| Tech Constraints: Python 3.12+, Flask, `main.py`, `templates/`, `static/`, `pytest` | PASS | Strictly followed |
| Tech Constraints: Plain HTML in Iteration 1 (no Jinja2 inheritance) | PASS | Self-contained plain HTML files served directly from `templates/` |
| Gates: No implementation code before KT-1 approval | PASS | Only planning/draft artifacts created prior to KT-1 |

## Project Structure

### Documentation (this feature)

```text
specs/001-personal-card-site/
├── spec.md              # Feature specification (FR-01..FR-12, AC-01.1..AC-12.1)
├── checklists/
│   └── requirements.md  # Spec quality checklist
├── plan.md              # This implementation plan (Draft)
├── research.md          # Phase 0 technical decisions
├── data-model.md        # Phase 1 static domain representation
├── quickstart.md        # Phase 1 validation guide & test drafts (AC-01.1..AC-12.1)
├── contracts/
│   └── http-routes.md   # Phase 1 HTTP route & error contract
└── tasks.md             # Phase 2 task breakdown (draft created)
```

### Source Code (target layout for post-KT-1 implementation)

```text
sdd-site-v5/
├── main.py                  # Flask app entry point (routes, 404/405 handlers, port 5000)
├── requirements.txt         # Pinned runtime & test dependencies (Flask, pytest)
├── static/
│   └── style.css            # Shared CSS stylesheet (header, nav active state, table borders, layout)
├── templates/
│   ├── index.html           # Plain HTML: Главная (/)
│   ├── poem.html            # Plain HTML: Стихотворение (/poem)
│   ├── table.html           # Plain HTML: Таблица (/table)
│   ├── about.html           # Plain HTML: Обо мне (/about)
│   └── 404.html             # Plain HTML: Russian 404 page with Home link
└── tests/
    └── test_iteration1.py   # pytest suite covering AC-01.1..AC-12.1 via Flask test_client()
```

**Structure Decision**: Single-project Flask layout matching the customer-mandated paths (`main.py`, `templates/`, `static/`, `tests/`, `requirements.txt`). Note that `specs/` and `.specify/` are excluded from the deliverable `iu41N*1.zip` archive per assignment rules (archive contains only `main.py`, `templates/`, `static/`).

## Architecture & Implementation Decisions

1. **Serving Plain Static HTML Without Jinja2 Inheritance (`templates/`)**:
   - `main.py` serves HTML files from `templates/` using `flask.send_from_directory` (or `Path(...).read_text(encoding="utf-8")` wrapped in `flask.Response(..., mimetype="text/html; charset=utf-8")`), avoiding Jinja2 template inheritance completely in Iteration 1.
   - Each of the four main pages (`index.html`, `poem.html`, `table.html`, `about.html`) includes the full document structure: `<header>` with `kutsenkoda_v5`, `<nav>` with the 4 ordered links (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), `<main>` content, `<title>` formatted as `<Page> — kutsenkoda_v5`, and `aria-current="page"` + `.active` CSS class on the active nav item.
2. **Routing & Undesirable-Behavior Handling (`FR-09`–`FR-12`)**:
   - Routes: `/` (`index.html`), `/poem` (`poem.html`), `/table` (`table.html`), `/about` (`about.html`).
   - All subpage routes use `strict_slashes=False` so trailing-slash variants (`/poem/`, `/table/`, `/about/`) return `200 OK` directly without 404 (`FR-12`).
   - Routes accept `methods=["GET"]` only; `POST`/`PUT`/`DELETE`/`PATCH` requests automatically trigger HTTP `405 Method Not Allowed` (`FR-10`), handled by `@app.errorhandler(405)` returning a clean UTF-8 Russian 405 response.
   - Unknown extra query parameters (`?foo=bar`) are naturally ignored by Flask static handlers (`FR-11`).
   - Unknown paths trigger `@app.errorhandler(404)` serving `templates/404.html` with status `404`, Russian error text, and a link `<a href="/">` to Home (`FR-09`).
3. **Variant 5 Content Accuracy (`FR-06`, `FR-07`, `FR-08`)**:
   - `templates/poem.html` renders **only** the literal Variant 5 HTML excerpt in `<main>` (no author caption or extra poem title above the excerpt per `S-03`).
   - `templates/table.html` uses `<table class="variant-table">` with `rowspan="3"` on cell `1`, `colspan="2" rowspan="3"` on cell `3`, cells `2`, `4`, `5` in column 2 across rows 1–3, and cells `6`, `7`, `8`, `9` across row 4, styled with `border-collapse: collapse` and visible `1px solid` borders (`A-06`).
   - `templates/about.html` displays `Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com` (`mailto:`), and `@pres_Kosti` (`S-02`).

## Testing Strategy (Draft)

- Every acceptance criterion `AC-01.1` through `AC-12.1` has at least one dedicated `pytest` function named `test_ac_XX_Y_<short_slug>` in `tests/test_iteration1.py`.
- Tests use a Flask `client` fixture (`app.config["TESTING"] = True`, `app.test_client()`) and parse HTML responses (using Python stdlib `html.parser` or regex/substring assertions, avoiding extra external parser dependencies unless needed) to verify structure, ordering, active nav highlighting, exact Variant 5 poem lines/punctuation, 4×4 table spans, and 404/405/query/trailing-slash behavior.
- Detailed test-case matrix and draft test skeleton are documented in [quickstart.md](quickstart.md).

## Post-Design Constitution Check

| Check | Status |
|---|---|
| No technology leakage into `spec.md` | PASS |
| Every `FR-01`–`FR-12` and `AC-01.1`–`AC-12.1` mapped to routes, files, and test drafts | PASS |
| No ORM, no JS frameworks, no external CDN assets | PASS |
| Ready for `tasks.md` decomposition after plan review and KT-1 spec approval | PASS |

## Complexity Tracking

*No Constitution violations. Table intentionally empty.*
