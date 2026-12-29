# Implementation Plan: Personal Card Website (Iteration 1, Variant 5)

**Branch**: `main` | **Date**: 2026-12-24 (Updated 2026-12-29) | **Spec**: [spec.md](spec.md)  
**Status**: Ready for KT-1 Instructor Approval (Customer Clarifications Resolved)

**Input**: Feature specification from `specs/001-personal-card-site/spec.md`

## Summary

Deliver a static, offline-capable four-page personal card website (`kutsenkoda_v5`, Variant `N = 5`) using Python 3.12+ and Flask (`main.py` at repository root, plain static HTML files in `templates/`, CSS in `static/`). Iteration 1 intentionally uses self-contained plain HTML files without Jinja2 inheritance (per `.specify/memory/constitution.md`, unifying the header and navigation into a shared base template is deferred to Iteration 2). Automated verification uses `pytest` with Flask's `app.test_client()` plus a subprocess startup check covering every functional, undesirable-behavior, responsive-layout, and startup-time criterion (`AC-01.1`–`AC-13.1`, `SC-003`).

> **Gate Notice (KT-1)**: Per `.specify/memory/constitution.md`, NO implementation code (`main.py`, `templates/*.html`, `static/*.css`) or active test execution commits may precede instructor approval of `spec.md` at **KT-1**. This document and its companion design/test drafts are planning artifacts only.

## Technical Context

**Language/Version**: Python 3.12+ (environment verified: Python 3.13.17)  
**Primary Dependencies**: Flask (web server and static/HTML routing), `pytest` (automated acceptance testing)  
**Storage**: N/A in Iteration 1 (all content is static informational HTML; SQLite `database.db` is deferred to Iteration 3)  
**Testing**: `pytest` executed from repository root against Flask `app.test_client()` and a cold-start `python main.py` subprocess timing check (no database required in Iteration 1)  
**Target Platform**: Localhost (`http://localhost:5000`) launched via single command `python main.py` on Windows/Linux/macOS  
**Project Type**: Web application (multi-page static informational Flask site)  
**Performance Goals**: Instant local response (< 50 ms per page request), cold-start readiness in `< 5.0` seconds from `python main.py` until `GET http://localhost:5000/` returns HTTP `200 OK` (`SC-003`)  
**Constraints**:
- Plain HTML files in `templates/` without Jinja2 template inheritance (`{% extends %}` / `{% include %}` prohibited in Iteration 1; shared layout deferred to Iteration 2)
- Stylesheets in `static/` only; zero external network resources, external fonts, images, scripts, or CDN frameworks (`A-07`, `SC-003`)
- UTF-8 encoding (`text/html; charset=utf-8` and UTF-8 file encoding) throughout for Cyrillic text and exact Variant 5 punctuation (`..`, leading comma)
- Responsive layout in `static/style.css` supporting narrow browser viewports down to `360px` width without overlapping header/nav elements or clipped content (`FR-13`, `AC-13.1`, `SC-006`)
- HTTP `200 OK` on valid `GET` routes, HTTP `404 Not Found` on unknown paths (`FR-09`), HTTP `405 Method Not Allowed` on unsupported write methods (`FR-10`), query parameters ignored safely (`FR-11`), `strict_slashes=False` on subpage routes (`FR-12`)
- No secrets, credentials, or frontend JS frameworks (React, Vue, etc.)
**Scale/Scope**: 4 main informational pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`) + 1 custom Russian 404 page (`templates/404.html`), 1 stylesheet (`static/style.css`), 13 functional requirements (`FR-01`–`FR-13`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Constitution Rule | Status | Notes |
|---|---|---|
| I. Spec as Source of Truth (`spec.md` free of tech choices) | PASS | Tech choices (Flask, HTTP status codes, UTF-8 encoding, CLI launch command, CSS rules, HTML tags) reside exclusively in `plan.md`/design docs; `spec.md` is technology-agnostic |
| II. Human-in-the-Loop & Clarifications (`S-01`–`S-06`, 2+ `question` Issues) | PASS | `S-01`–`S-06` recorded; Issues [#4](https://github.com/XOMAKOST/sdd-site-v5/issues/4) and [#5](https://github.com/XOMAKOST/sdd-site-v5/issues/5) (`question`) answered by customer and reflected in `spec.md`; ready for KT-1 approval |
| III. Traceability & Test-First (`FR-xx` → `T-yy` → commit → `test_ac_xx_y_...`) | PASS (Planned) | All 13 `AC-xx.y` + `SC-003` mapped to `test_ac_xx_y_...` in [quickstart.md](quickstart.md) and `README.md` |
| IV. Task Isolation & Session Discipline | PASS (Planned) | Decomposed into 8 vertical slices (`T-01`–`T-08`) in [tasks.md](tasks.md) |
| V. Language & Artifact Separation | PASS | Chat in Russian; SDD docs in English; Git commits in Russian |
| Tech Constraints: Python 3.12+, Flask, `main.py`, `templates/`, `static/`, `pytest` | PASS | Strictly followed |
| Tech Constraints: Plain HTML in Iteration 1 (no Jinja2 inheritance) | PASS | Self-contained plain HTML files served directly from `templates/` |
| Gates: No implementation code before KT-1 approval | PASS | Only planning/spec artifacts created prior to KT-1 |

## Project Structure

### Documentation (this feature)

```text
specs/001-personal-card-site/
├── spec.md              # Feature specification (FR-01..FR-13, AC-01.1..AC-13.1)
├── checklists/
│   └── requirements.md  # Spec quality checklist
├── plan.md              # This implementation plan
├── research.md          # Phase 0 technical decisions
├── data-model.md        # Phase 1 static domain representation
├── quickstart.md        # Phase 1 validation guide & test drafts (AC-01.1..AC-13.1, SC-003)
├── contracts/
│   └── http-routes.md   # Phase 1 HTTP route & error contract
└── tasks.md             # Phase 2 task breakdown (T-01..T-08)
```

### Source Code (target layout for post-KT-1 implementation)

```text
sdd-site-v5/
├── main.py                  # Flask app entry point (routes, 404/405 handlers, port 5000)
├── requirements.txt         # Pinned runtime & test dependencies (Flask, pytest)
├── static/
│   └── style.css            # Shared CSS stylesheet (header, nav active state, responsive rules, table borders)
├── templates/
│   ├── index.html           # Plain HTML: Главная (/)
│   ├── poem.html            # Plain HTML: Стихотворение (/poem)
│   ├── table.html           # Plain HTML: Таблица (/table)
│   ├── about.html           # Plain HTML: Обо мне (/about)
│   └── 404.html             # Plain HTML: Russian 404 page with Home link
└── tests/
    └── test_iteration1.py   # pytest suite covering AC-01.1..AC-13.1 and SC-003
```

**Structure Decision**: Single-project Flask layout matching the customer-mandated paths (`main.py`, `templates/`, `static/`, `tests/`, `requirements.txt`). Note that `specs/` and `.specify/` are excluded from the deliverable `iu41N*1.zip` archive per assignment rules (archive contains only `main.py`, `templates/`, `static/`).

## Architecture & Implementation Decisions

1. **Serving Plain Static HTML Without Jinja2 Inheritance (`templates/`)**:
   - `main.py` serves UTF-8 HTML files from `templates/` using `flask.send_from_directory` (or `Path(...).read_text(encoding="utf-8")` wrapped in `flask.Response(..., mimetype="text/html; charset=utf-8")`), avoiding Jinja2 template inheritance (`{% extends %}` / `{% include %}`) completely in Iteration 1.
   - Each of the four main pages (`index.html`, `poem.html`, `table.html`, `about.html`) includes `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, `<header>` with `kutsenkoda_v5`, `<nav>` with the 4 ordered links (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), `<main>` content, `<title>` formatted as `<Page> — kutsenkoda_v5`, `<h1>` matching the current section, and `aria-current="page"` + `.active` CSS class on the active nav item.
2. **Routing & Undesirable-Behavior Handling (`FR-09`–`FR-12`)**:
   - Routes: `/` (`index.html`), `/poem` (`poem.html`), `/table` (`table.html`), `/about` (`about.html`) all return HTTP `200 OK`.
   - Subpage routes use `strict_slashes=False` so trailing-slash variants (`/poem/`, `/table/`, `/about/`) return `200 OK` directly without 404 (`FR-12`).
   - Routes accept `methods=["GET"]` only; `POST`/`PUT`/`DELETE`/`PATCH` requests automatically trigger HTTP `405 Method Not Allowed` (`FR-10`), handled by `@app.errorhandler(405)` returning a clean UTF-8 Russian 405 response.
   - Unknown extra query parameters (`?foo=bar`) are naturally ignored by Flask static handlers (`FR-11`).
   - Unknown paths trigger `@app.errorhandler(404)` serving `templates/404.html` with HTTP status `404`, Russian 404 message, and `<a href="/">` link to Home (`FR-09`).
3. **Variant 5 Content Accuracy (`FR-04`, `FR-06`, `FR-07`, `FR-08`)**:
   - `templates/index.html` presents a student-authored Russian welcome greeting introducing the four sections of the site (`Issue #4`, `S-06`).
   - `templates/poem.html` displays `<h1>Стихотворение</h1>` (`FR-03`, confirmed by customer in `Issue #4`) followed by `<section class="poem-excerpt">` containing **only** the literal Variant 5 HTML excerpt (three `<p>` blocks, exact `<br>` breaks, leading comma, `..`), with no author caption or poem title inside or above the excerpt block (`S-03`).
   - `templates/table.html` wraps `<table class="variant-table">` in `<div class="table-wrapper">`, using `rowspan="3"` on cell `1`, `colspan="2" rowspan="3"` on cell `3`, cells `2`, `4`, `5` in column 2 across rows 1–3, and cells `6`, `7`, `8`, `9` across row 4, styled with `border-collapse: collapse` and visible `1px solid` borders (`A-06`).
   - `templates/about.html` displays `Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com` (`mailto:`), and `@pres_Kosti` (`S-02`, `Issue #5`).
4. **Responsive Layout & Narrow Viewport Readability (`FR-13`, `AC-13.1`, `SC-006`)**:
   - `static/style.css` sets `box-sizing: border-box`, fluid page container (`max-width: 900px; width: 100%; margin: 0 auto; padding: ...`), non-overlapping `<header>` and `<nav>` block stacking (`display: flex; flex-wrap: wrap; gap: ...` on `.nav-list`), readable line wrapping (`overflow-wrap: break-word`), `.table-wrapper { width: 100%; overflow-x: auto; }` so the 4-column table stays readable without clipping or breaking layout, and `@media (max-width: 600px)` rules reducing padding/margins cleanly down to `360px` viewport width.
5. **Startup Time & Offline Verification (`SC-003`)**:
   - `main.py` starts Flask via `app.run(host="127.0.0.1", port=5000)` when executed directly (`if __name__ == "__main__":`).
   - Automated test `test_sc_003_startup_within_5_seconds` launches `python main.py` (or a dynamically bound test subprocess) and verifies HTTP `200 OK` from `/` within `< 5.0` seconds before terminating the process cleanly; `test_sc_003_offline_no_external_assets` verifies zero `http://` or `https://` asset URLs in HTML/CSS.

## Testing Strategy

- Every acceptance criterion `AC-01.1` through `AC-13.1` plus `SC-003` has at least one dedicated `pytest` function named `test_ac_XX_Y_<short_slug>` (and `test_sc_003_...`) in `tests/test_iteration1.py`.
- Tests use a Flask `client` fixture (`app.config["TESTING"] = True`, `app.test_client()`) and Python stdlib `html.parser` / regex checks to verify DOM order, active nav highlighting, exact Variant 5 poem lines/punctuation, 4×4 table spans, 404/405/query/trailing-slash behavior, responsive CSS rules, offline assets, and cold-start timing `< 5.0` seconds.
- Detailed test-case matrix is documented in [quickstart.md](quickstart.md).

## Post-Design Constitution Check

| Check | Status |
|---|---|
| No technology leakage into `spec.md` | PASS |
| Every `FR-01`–`FR-13` and `AC-01.1`–`AC-13.1` mapped to routes, files, and test drafts | PASS |
| No ORM, no JS frameworks, no external CDN assets | PASS |
| Ready for KT-1 instructor approval before executing `T-01` | PASS |

## Complexity Tracking

*No Constitution violations. Table intentionally empty.*
