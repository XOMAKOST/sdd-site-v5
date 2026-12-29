# Quickstart & Test Plan: Iteration 1 (Variant 5)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 (Updated 2026-12-29) | **Status**: Ready for KT-1 Approval

> **Important**: Implementation files (`main.py`, `templates/`, `static/`, `tests/`) and executable test runs occur **after** instructor approval at **KT-1**. This document defines the validation runbook and the complete **test specification** (`AC-01.1`–`AC-13.1`, `SC-003`) ready to be materialized in `tests/test_iteration1.py`.

## Prerequisites (Post-KT-1 Setup)

```bash
python -m pip install -r requirements.txt
```

Target `requirements.txt`:
- `Flask>=3.0,<4.0`
- `pytest>=8.0,<9.0`

## Run & Smoke Validation Commands

1. Start server from repository root:
   ```bash
   python main.py
   ```
   Expected: Flask development server listening on `http://localhost:5000` and responding with HTTP `200 OK` within `< 5.0` seconds (`SC-003`).
2. Run automated acceptance suite from repository root:
   ```bash
   pytest
   ```
   Expected: All acceptance tests (`test_ac_01_1_...` through `test_ac_13_1_...` and `test_sc_003_...`) pass with exit code `0`.
3. Manual browser smoke verification (for `FR-13` / `SC-006`):
   - Open `/`, `/poem`, `/table`, `/about` in a browser at desktop width (`1280px`) and narrowed width (`360px` via DevTools responsive mode or resized window).
   - Confirm navigation links wrap cleanly below `kutsenkoda_v5` without overlapping text, content does not clip, and on `/table` all 9 cells remain readable inside `.table-wrapper`.

---

## Automated Test Draft Matrix (`tests/test_iteration1.py`)

Every acceptance criterion in `spec.md` maps 1-to-1 to one or more `pytest` functions using a shared `client` fixture (`app.config["TESTING"] = True`, `with app.test_client() as client: yield client`).

| Test Function Name | Requirement / AC | Setup & Request | Exact Assertions |
|---|---|---|---|
| `test_ac_01_1_site_title_on_all_pages` | `FR-01` / `AC-01.1` | `GET` `/`, `/poem`, `/table`, `/about` | Status `200`; `<header>` contains exact text `kutsenkoda_v5` on every page |
| `test_ac_02_1_navigation_menu_order` | `FR-02` / `AC-02.1` | `GET` `/`, `/poem`, `/table`, `/about` | `<nav>` appears after `<header>` and contains exactly 4 links in order: `Главная` (`/`), `Стихотворение` (`/poem`), `Таблица` (`/table`), `Обо мне` (`/about`) |
| `test_ac_03_1_active_menu_item_and_title` | `FR-03` / `AC-03.1` | `GET` each of `/`, `/poem`, `/table`, `/about` | Exactly 1 nav link has `class="active"` (and `aria-current="page"`), matching the current page; `<title>` equals `<Page> — kutsenkoda_v5`; `<h1>` equals `<Page>` (including `Стихотворение` per Issue #4) |
| `test_ac_04_1_home_page_greeting` | `FR-04` / `AC-04.1` | `GET /` | Status `200`; response contains non-empty Russian welcome greeting inside `<main>` (`S-06`, Issue #4) |
| `test_ac_05_1_navigation_links_reachable` | `FR-05` / `AC-05.1` | Parse `href`s from `/` `<nav>` and `GET` each link | Every link resolves to status `200` and renders distinct page content |
| `test_ac_06_1_poem_exact_variant5_rendering` | `FR-06` / `AC-06.1` | `GET /poem` | Status `200`; `<h1>Стихотворение</h1>` appears above `<section class="poem-excerpt">`; `<section class="poem-excerpt">` contains **only** the 3 `<p>` tags matching Variant 5 verbatim (including `<br>`, leading `, парадоксов друг,`, and `бог изобретатель..`), with no author caption (`Пушкин`) or poem title inside the excerpt container |
| `test_ac_07_1_table_exact_variant5_geometry` | `FR-07` / `AC-07.1` | `GET /table` | Status `200`; `<table>` has 4 `<tr>` rows and 9 `<td>` cells (`1`..`9`); cell `1` has `rowspan="3"`; cell `3` has `colspan="2"` and `rowspan="3"`; cells `2,4,5` sit in rows 1–3; cells `6,7,8,9` fill row 4; `/static/style.css` defines visible table cell borders |
| `test_ac_08_1_about_page_owner_and_contacts` | `FR-08` / `AC-08.1` | `GET /about` | Status `200`; contains `Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, and `@pres_Kosti` |
| `test_ac_09_1_unknown_route_returns_404_with_home_link` | `FR-09` / `AC-09.1` | `GET /unknown-page`, `GET /nested/missing/path` | Status `404`; Russian 404 error message present; `<a href="/">` link back to Home present |
| `test_ac_10_1_unsupported_write_methods_return_405` | `FR-10` / `AC-10.1` | `POST` to `/`, `/poem`, `/table`, `/about`; `PUT /table`; `DELETE /about` | Status `405` on every write request; Russian error message returned |
| `test_ac_11_1_unknown_query_params_ignored` | `FR-11` / `AC-11.1` | `GET /?unexpected=1&x=test`, `GET /poem?foo=bar`, `GET /table?sort=desc`, `GET /about?id=99` | Status `200`; normal page content rendered; no `Traceback` / error leakage |
| `test_ac_12_1_trailing_slash_routes_resolve` | `FR-12` / `AC-12.1` | `GET /poem/`, `GET /table/`, `GET /about/` | Status `200` (not `404`) and renders the corresponding page |
| `test_ac_13_1_responsive_layout_styles` | `FR-13` / `AC-13.1` | `GET` `/`, `/poem`, `/table`, `/about` and `/static/style.css` | Every HTML page includes `<meta name="viewport" content="width=device-width, initial-scale=1.0">`; `/table` wraps `<table class="variant-table">` in `.table-wrapper`; `static/style.css` defines `box-sizing: border-box`, wrapping navigation (`flex-wrap: wrap`), `.table-wrapper` (`overflow-x: auto`), and `@media (max-width: ...)` rules for narrow screens |
| `test_sc_003_offline_no_external_assets` | `SC-003` / `A-07` | `GET` `/`, `/poem`, `/table`, `/about`, and `/static/style.css` | No external `http://` or `https://` asset references (fonts, scripts, CDNs) in HTML or CSS |
| `test_sc_003_startup_within_5_seconds` | `SC-003` | Spawn `python main.py` subprocess (or verify `main.py` server startup) and poll `http://127.0.0.1:5000/` | Server responds with HTTP `200 OK` in `< 5.0` seconds from process start; subprocess terminated cleanly in `finally` block |

## Draft `pytest` Skeleton (For Review — Write to `tests/test_iteration1.py` After KT-1)

```python
from html.parser import HTMLParser
import time
import subprocess
import sys
import urllib.request
import pytest

from main import app


@pytest.fixture
def client():
    app.config["TESTING"] = True
    with app.test_client() as test_client:
        yield test_client


class NavParser(HTMLParser):
    """Extract <header> text, <title>, <h1>, and <nav> links in order."""
    ...


class TableParser(HTMLParser):
    """Extract <tr> rows and <td> (text, rowspan, colspan) attributes."""
    ...
```

> Full implementation of `tests/test_iteration1.py` will follow the red-green cycle in Iteration 1 implementation tasks (`tasks.md`) immediately after **KT-1** approval.
