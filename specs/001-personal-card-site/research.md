# Research & Technical Decisions: Iteration 1 (Variant 5)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 (Updated 2026-12-29) | **Status**: Ready for KT-1

## Decision 1: Plain HTML Serving Without Jinja2 Inheritance

- **Decision**: Serve plain static HTML files stored in `templates/` (`index.html`, `poem.html`, `table.html`, `about.html`, `404.html`) directly via `flask.send_from_directory` (with `make_response(..., 404)` for the 404 handler) and link CSS via `/static/style.css`. Ensure `Content-Type: text/html; charset=utf-8` and `<meta charset="utf-8">` on every page.
- **Rationale**: `.specify/memory/constitution.md` explicitly mandates plain static HTML without Jinja2 template inheritance in Iteration 1, deferring Jinja2 `{% extends %}` to Iteration 2. Using `send_from_directory` guarantees zero template-engine syntax in Iteration 1 HTML files while keeping them in `templates/` for Iteration 2 migration, and explicit UTF-8 headers/encoding preserve Cyrillic text and Variant 5 punctuation verbatim.
- **Alternatives considered**:
  - `render_template()` with plain HTML files: also works, but `send_from_directory` enforces at runtime that no Jinja2 blocks are accidentally evaluated in Iteration 1.
  - Inline HTML strings in `main.py`: violates the `templates/` directory rule in the constitution.

## Decision 2: URL Paths and Trailing-Slash Resolution (`FR-12`)

- **Decision**: Use short English URL paths (`/`, `/poem`, `/table`, `/about`) paired with Russian navigation labels (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), and set `strict_slashes=False` on `/poem`, `/table`, and `/about`.
- **Rationale**: Short ASCII routes avoid percent-encoded Cyrillic URLs in logs/tests, while `strict_slashes=False` ensures both `/poem` and `/poem/` return HTTP `200 OK` directly without redirecting or returning `404` (`FR-12`, `AC-12.1`).

## Decision 3: Active Page Indicator & Poem Section Heading (`FR-03`, `FR-06`, Issue #4)

- **Decision**: Mark the current page in each static HTML file using three consistent signals:
  1. CSS class `active` and `aria-current="page"` on the matching `<a>` link in `<nav>` (absent on the other three links).
  2. `<title>` formatted as `<Page Name> — kutsenkoda_v5`.
  3. Main section heading (`<h1>`) identifying the current section across all 4 pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`).
- **Resolution confirmed by customer (Issue #4)**: On `Стихотворение`, the section heading `<h1>Стихотворение</h1>` sits above `<section class="poem-excerpt">`, while `<section class="poem-excerpt">` itself contains **only** the three `<p>` elements from Variant 5 with **no** author name (`А. С. Пушкин`) and **no** poem title inside or above the excerpt block (`S-03`, `FR-06`).

## Decision 4: Unsupported Methods & Error Pages (`FR-09`, `FR-10`, Issue #5)

- **Decision**: Restrict all informational routes to `methods=["GET"]` and register `@app.errorhandler(404)` and `@app.errorhandler(405)` returning UTF-8 Russian messages and HTTP status codes `404` and `405`.
- **Rationale**: Satisfies `FR-09` (Russian 404 page with `<a href="/">` Home link, confirmed in Issue #5) and `FR-10` (status `405` on write methods like `POST`, `PUT`, `DELETE`, `PATCH`) cleanly without exposing stack traces or Werkzeug default English error pages.

## Decision 5: HTML Inspection in `pytest` Without Heavy Dependencies

- **Decision**: Write `pytest` tests using Flask's `app.test_client()` and Python's standard library `html.parser.HTMLParser` (plus `re` / string checks) to verify DOM order, active nav link exclusivity, exact poem paragraphs/line breaks, and 4×4 table `rowspan`/`colspan` geometry.
- **Rationale**: Keeps `requirements.txt` minimal (`Flask`, `pytest`), fast, and 100% offline-reproducible.

## Decision 6: Narrow Viewport Readability (`FR-13`) & Startup Timing Verification (`SC-003`)

- **Decision**:
  - Include `<meta name="viewport" content="width=device-width, initial-scale=1.0">` in every HTML page, apply `box-sizing: border-box`, `flex-wrap: wrap` on `.nav-list`, `@media (max-width: 600px)` spacing adjustments, and `<div class="table-wrapper">` (`overflow-x: auto`) around `<table class="variant-table">` in `static/style.css`.
  - Verify `SC-003` startup time (`< 5.0` seconds) using a `pytest` subprocess test that launches `python main.py` (or a free local port wrapper) and polls `GET /` until HTTP `200 OK` is received, recording elapsed wall-clock seconds (`< 5.0`), alongside static inspection confirming zero external `http://`/`https://` assets.
- **Rationale**: Gives concrete, repeatable automated and visual verification for both additional review requirements (`FR-13` narrow viewport readability and `SC-003` startup timing).
