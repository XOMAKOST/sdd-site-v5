# Tasks: Personal Card Website (Iteration 1, Variant 5)

**Input**: Design documents from `specs/001-personal-card-site/`  
**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/http-routes.md](contracts/http-routes.md), [quickstart.md](quickstart.md)  
**Status**: Planned (Do NOT execute implementation tasks until instructor approves `spec.md` at **KT-1** and commits are approved)

**Tests**: Required for every acceptance criterion (`AC-01.1`–`AC-13.1`, `SC-003`) per `.specify/memory/constitution.md`, written test-first (red → green) in `tests/test_iteration1.py`.

## Format & Conventions

- Every task represents a thin vertical slice sized for a single focused session.
- Task commits follow `.specify/memory/constitution.md`: one commit before starting and one Russian commit per completed task prefixed with `T-XX [FR-YY] ...`.
- `[P]` marks tasks that can run in parallel (touching independent files after prerequisites are ready).
- `[USn]` links the task to its User Story from `spec.md`.

---

## Phase 1: Setup (Post-KT-1 Initialization)

**Purpose**: Establish the runnable Flask project skeleton, dependencies, and responsive base CSS structure before building user stories.

- [ ] T-01 [FR-01, FR-02, FR-03, FR-13] Create `requirements.txt` (`Flask`, `pytest`), directory layout (`templates/`, `static/`, `tests/`), base Flask entry point in `main.py` (listening on `http://localhost:5000` with UTF-8 static HTML serving helper), and responsive base layout/header/wrapping navigation styles in `static/style.css` (`box-sizing: border-box`, `flex-wrap: wrap`, `@media` rules for viewports down to `360px`).

**Checkpoint**: `python -c "import main"` imports cleanly and `pytest` runs (0 collected or baseline smoke).

---

## Phase 2: User Story 1 — Navigate the Personal Website (Priority: P1, MVP)

**Goal**: Visitor lands immediately on the Home page (`Главная`) with the `kutsenkoda_v5` header, ordered 4-item navigation menu directly below it, active page highlighting, tab title, and student-defined Russian greeting.

**Independent Test**: `pytest -k "ac_01_1 or ac_02_1 or ac_03_1 or ac_04_1"` passes for `/` and confirms header, 4 ordered nav links, single active indicator, tab title, and Russian welcome text.

- [ ] T-02 [US1] [FR-01, FR-02, FR-03, FR-04, FR-13] Vertical slice for Home page (`/`): write failing tests `test_ac_01_1_site_title_on_all_pages`, `test_ac_02_1_navigation_menu_order`, `test_ac_03_1_active_menu_item_and_title`, `test_ac_04_1_home_page_greeting`, and `test_ac_13_1_responsive_layout_styles` (for `/` first, extended to all 4 pages as subpages land) in `tests/test_iteration1.py`; implement plain HTML `templates/index.html` (no Jinja2 inheritance, viewport meta tag, student-authored Russian greeting per Issue #4), active nav CSS in `static/style.css`, and `GET /` route in `main.py`.

**Checkpoint**: `GET /` works end-to-end in browser and passes Home tests.

---

## Phase 3: User Story 2 — View Variant 5 Poem and Table (Priority: P1)

**Goal**: Dedicated pages render the `Стихотворение` section heading + exact Variant 5 Pushkin excerpt and the exact 4×4 merged-cell table `1`–`9` (`Таблица`) with consistent header, menu, active state, and narrow-viewport readability.

**Independent Test**: `pytest -k "ac_06_1 or ac_07_1"` passes and browser inspection confirms exact Variant 5 poem line breaks/punctuation and 4×4 table spans.

- [ ] T-03 [US2] [FR-01, FR-02, FR-03, FR-06, FR-13] Vertical slice for `Стихотворение` (`/poem`): add `test_ac_06_1_poem_exact_variant5_rendering` (and extend `ac_01_1`–`ac_03_1`, `ac_13_1` checks for `/poem`) in `tests/test_iteration1.py`; implement plain HTML `templates/poem.html` with `<h1>Стихотворение</h1>` (`FR-03`, Issue #4) and `<section class="poem-excerpt">` below it containing **only** the literal Variant 5 excerpt (no author caption or poem title inside or above the excerpt block per `S-03`), and add `GET /poem` route in `main.py`.
- [ ] T-04 [US2] [FR-01, FR-02, FR-03, FR-07, FR-13] Vertical slice for `Таблица` (`/table`): add `test_ac_07_1_table_exact_variant5_geometry` (and extend `ac_01_1`–`ac_03_1`, `ac_13_1` checks for `/table`) in `tests/test_iteration1.py`; implement plain HTML `templates/table.html` with `<div class="table-wrapper">` and 4×4 bordered table (`1`–`9` spans), add `.variant-table` border/cell and `.table-wrapper` (`overflow-x: auto`) styles in `static/style.css`, and add `GET /table` route in `main.py`.

**Checkpoint**: `/poem` and `/table` match Variant 5 specifications verbatim and pass all associated tests.

---

## Phase 4: User Story 3 — View Owner Information and Contact Details (Priority: P2)

**Goal**: Visitors can open `Обо мне` to view owner identification and contact methods, and all 4 menu links navigate cleanly across the entire site.

**Independent Test**: `pytest -k "ac_05_1 or ac_08_1"` passes and every link in the navigation menu across all 4 pages resolves to HTTP 200.

- [ ] T-05 [US3] [FR-01, FR-02, FR-03, FR-05, FR-08, FR-13] Vertical slice for `Обо мне` (`/about`) and full navigation verification: add `test_ac_08_1_about_page_owner_and_contacts` and `test_ac_05_1_navigation_links_reachable` (plus full 4-page sweep for `ac_01_1`–`ac_03_1`, `ac_13_1`) in `tests/test_iteration1.py`; implement plain HTML `templates/about.html` (`Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, `@pres_Kosti` per Issue #5) and `GET /about` route in `main.py`.

**Checkpoint**: All 4 main pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`) are implemented, linked, and verified.

---

## Phase 5: User Story 4 — Handle Invalid Requests Gracefully (Priority: P2)

**Goal**: Non-existent paths, unsupported HTTP write methods, unexpected query parameters, and trailing-slash subpage URLs behave safely and predictably.

**Independent Test**: `pytest -k "ac_09_1 or ac_10_1 or ac_11_1 or ac_12_1"` passes with 0 errors.

- [ ] T-06 [US4] [FR-09] Vertical slice for unknown URLs (`404`): add `test_ac_09_1_unknown_route_returns_404_with_home_link` in `tests/test_iteration1.py`; implement plain HTML `templates/404.html` (Russian 404 error message + `<a href="/">` return link per Issue #5) and `@app.errorhandler(404)` in `main.py`.
- [ ] T-07 [US4] [FR-10, FR-11, FR-12] Vertical slice for method restrictions (`405`), unexpected query parameters, and trailing slashes: add `test_ac_10_1_unsupported_write_methods_return_405`, `test_ac_11_1_unknown_query_params_ignored`, and `test_ac_12_1_trailing_slash_routes_resolve` in `tests/test_iteration1.py`; enforce `methods=["GET"]`, `@app.errorhandler(405)` (Russian 405 response), and `strict_slashes=False` on `/poem`, `/table`, `/about` in `main.py`.

**Checkpoint**: All 13 functional and undesirable-behavior requirements (`FR-01`–`FR-13`) pass automated tests.

---

## Phase 6: Polish, Traceability & KT-2 Packaging

**Purpose**: Final cross-cutting verification (startup time `< 5.0`s, offline check, narrow viewport smoke test), documentation sync, and deliverable readiness check.

- [ ] T-08 [FR-01..FR-13] Add `test_sc_003_offline_no_external_assets` and `test_sc_003_startup_within_5_seconds` in `tests/test_iteration1.py`; run full `pytest` suite from repository root and manual browser smoke test on `http://localhost:5000` at both `1280px` and `360px` widths (`FR-13`, `SC-006`); update Traceability Matrix status in `README.md` (`Status` → `Implemented & Verified`); verify no Jinja2 inheritance or external network calls exist; prepare `iu41N*1.zip` containing only `main.py`, `templates/`, and `static/`.

---

## Dependencies & Execution Order

1. **Gate**: Instructor approval of `spec.md` (**KT-1**) + user approval of `plan.md` & `tasks.md` MUST complete before starting `T-01`.
2. **Sequential Core**: `T-01` (Setup) → `T-02` (`US1` Home page).
3. **Story Slices (`US2`)**: `T-03` (`/poem`) and `T-04` (`/table`) are functionally independent after `T-02` and should run sequentially in separate focused commits since both modify `main.py` and `tests/test_iteration1.py`.
4. **Completion Slices**: `T-05` (`/about` + full nav test) → `T-06` (`404`) → `T-07` (`405`, query params, trailing slashes) → `T-08` (Startup timing, responsive browser verification, Traceability & KT-2 packaging).
