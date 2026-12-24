# Research & Technical Decisions: Iteration 1 (Variant 5)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 | **Status**: Draft

## Decision 1: Plain HTML Serving Without Jinja2 Inheritance

- **Decision**: Serve plain static HTML files stored in `templates/` (`index.html`, `poem.html`, `table.html`, `about.html`, `404.html`) directly via `flask.send_from_directory` (with `make_response(..., 404)` for the 404 handler) and link CSS via `/static/style.css`.
- **Rationale**: `.specify/memory/constitution.md` explicitly mandates plain static HTML without Jinja2 template inheritance in Iteration 1, deferring Jinja2 `{% extends %}` to Iteration 2. Using `send_from_directory` guarantees zero template-engine syntax in Iteration 1 HTML files while keeping them in the required `templates/` directory for seamless migration to Jinja2 in Iteration 2.
- **Alternatives considered**:
  - `render_template()` with plain HTML files: also works, but `send_from_directory` enforces at the runtime level that no Jinja2 blocks are accidentally evaluated in Iteration 1.
  - Inline HTML strings in `main.py`: violates the `templates/` directory rule in the constitution.

## Decision 2: URL Paths and Trailing-Slash Resolution (`FR-12`)

- **Decision**: Use short English URL paths (`/`, `/poem`, `/table`, `/about`) paired with Russian navigation labels (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), and set `strict_slashes=False` on `/poem`, `/table`, and `/about`.
- **Rationale**: Short ASCII routes avoid percent-encoded Cyrillic URLs in logs/tests, while `strict_slashes=False` ensures both `/poem` and `/poem/` return `200 OK` directly without redirecting or returning `404` (`FR-12`, `AC-12.1`).
- **Alternatives considered**:
  - Default `strict_slashes=True` with `/poem/`: would return `308` redirect on `/poem`, or `404` on `/poem/` if registered without trailing slash. `strict_slashes=False` handles both cleanly with status `200`.

## Decision 3: Active Page Indicator Mechanism (`FR-03`, `S-04`)

- **Decision**: Mark the current page in each static HTML file using three consistent signals:
  1. CSS class `active` and `aria-current="page"` on the matching `<a>` link in `<nav>` (absent on the other three links).
  2. `<title>` formatted as `<Page Name> — kutsenkoda_v5` (and `Главная — kutsenkoda_v5` on Home).
  3. Main page heading (`<h1>`) identifying the current section (on `Стихотворение`, careful placement or visually separated heading vs. fragment? Wait — check `S-03`!).
- **Clarification check on `S-03` vs `S-04` for `Стихотворение`**:
  - `S-03` specifies: *"no author caption or extra title above the fragment"* (`FR-06`: *"no author caption or extra title above the excerpt"*).
  - `S-04` specifies: *"showing the current section name in the browser tab title (e.g., `Таблица — kutsenkoda_v5`) and page heading"*.
  - **Resolution in design**: On `Стихотворение`, the section heading `<h1>Стихотворение</h1>` identifies the page section itself (matching `S-04`), while the `<section class="poem-excerpt">` immediately below contains **only** the three `<p>` elements from Variant 5 with **no** author name (`А. С. Пушкин`) and **no** poem title above the fragment (`S-03`). All 4 pages therefore follow a uniform structure (`<h1>` = section name, `<title>` = `<Section> — kutsenkoda_v5`, `<nav>` active item).

## Decision 4: Unsupported Methods & Error Pages (`FR-09`, `FR-10`)

- **Decision**: Restrict all informational routes to `methods=["GET"]` and register `@app.errorhandler(404)` and `@app.errorhandler(405)` returning UTF-8 Russian messages and appropriate HTTP status codes (`404` and `405`).
- **Rationale**: Satisfies `FR-09` (Russian 404 page with Home link) and `FR-10` (status 405 on write methods like `POST`, `PUT`, `DELETE`, `PATCH`) cleanly without exposing stack traces or Werkzeug default English error pages.

## Decision 5: HTML Inspection in `pytest` Without Heavy Dependencies

- **Decision**: Write `pytest` tests using Flask's `app.test_client()` and Python's standard library `html.parser.HTMLParser` (plus `re` / string checks) to verify DOM order, active nav link exclusivity, exact poem paragraphs/line breaks, and 4×4 table `rowspan`/`colspan` geometry.
- **Rationale**: Keeps `requirements.txt` minimal (`Flask`, `pytest`), fast, and 100% offline-reproducible.
