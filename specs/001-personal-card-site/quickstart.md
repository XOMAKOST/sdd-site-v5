# Quickstart & Test Plan Draft: Iteration 1 (Variant 5)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 | **Status**: Draft (Pending KT-1 Approval)

> **Important**: Implementation files (`main.py`, `templates/`, `static/`) and executable test runs occur **after** instructor approval at **KT-1**. This document defines the validation runbook and the complete **test draft specification** (`AC-01.1`–`AC-12.1`) ready to be materialized in `tests/test_iteration1.py`.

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
   Expected: Flask development server listening on `http://localhost:5000`.
2. Run automated acceptance suite from repository root:
   ```bash
   pytest
   ```
   Expected: All 12+ acceptance tests (`test_ac_01_1_...` through `test_ac_12_1_...`) pass with exit code `0`.

---

## Automated Test Draft Matrix (`tests/test_iteration1.py`)

Every acceptance criterion in `spec.md` maps 1-to-1 to one or more `pytest` functions using a shared `client` fixture (`app.config["TESTING"] = True`, `with app.test_client() as client: yield client`).

| Test Function Name | Requirement / AC | Setup & Request | Exact Assertions |
|---|---|---|---|
| `test_ac_01_1_site_title_on_all_pages` | `FR-01` / `AC-01.1` | `GET` `/`, `/poem`, `/table`, `/about` | Status `200`; `<header>` contains exact text `kutsenkoda_v5` on every page |
| `test_ac_02_1_navigation_menu_order` | `FR-02` / `AC-02.1` | `GET` `/`, `/poem`, `/table`, `/about` | `<nav>` appears after `<header>` and contains exactly 4 links in order: `Главная` (`/`), `Стихотворение` (`/poem`), `Таблица` (`/table`), `Обо мне` (`/about`) |
| `test_ac_03_1_active_menu_item_and_title` | `FR-03` / `AC-03.1` | `GET` each of `/`, `/poem`, `/table`, `/about` | Exactly 1 nav link has `class="active"` (and `aria-current="page"`), matching the current page; `<title>` equals `<Page> — kutsenkoda_v5`; `<h1>` identifies `<Page>` |
| `test_ac_04_1_home_page_greeting` | `FR-04` / `AC-04.1` | `GET /` | Status `200`; response contains non-empty Russian welcome greeting inside `<main>` |
| `test_ac_05_1_navigation_links_reachable` | `FR-05` / `AC-05.1` | Parse `href`s from `/` `<nav>` and `GET` each link | Every link resolves to status `200` and renders distinct page content |
| `test_ac_06_1_poem_exact_variant5_rendering` | `FR-06` / `AC-06.1` | `GET /poem` | Status `200`; `<section class="poem-excerpt">` contains 3 `<p>` tags matching Variant 5 verbatim (including `<br>`, leading `, парадоксов друг,`, and `бог изобретатель..`); no author caption (`Пушкин`) or extra poem title inside the fragment container |
| `test_ac_07_1_table_exact_variant5_geometry` | `FR-07` / `AC-07.1` | `GET /table` | Status `200`; `<table>` has 4 `<tr>` rows and 9 `<td>` cells (`1`..`9`); cell `1` has `rowspan="3"`; cell `3` has `colspan="2"` and `rowspan="3"`; cells `2,4,5` sit in rows 1–3; cells `6,7,8,9` fill row 4; `/static/style.css` defines table cell borders |
| `test_ac_08_1_about_page_owner_and_contacts` | `FR-08` / `AC-08.1` | `GET /about` | Status `200`; contains `Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, and `@pres_Kosti` |
| `test_ac_09_1_unknown_route_returns_404_with_home_link` | `FR-09` / `AC-09.1` | `GET /unknown-page`, `GET /nested/missing/path` | Status `404`; Russian error message present; `<a href="/">` link back to Home present |
| `test_ac_10_1_unsupported_write_methods_return_405` | `FR-10` / `AC-10.1` | `POST` to `/`, `/poem`, `/table`, `/about`; `PUT /table`; `DELETE /about` | Status `405` on every write request |
| `test_ac_11_1_unknown_query_params_ignored` | `FR-11` / `AC-11.1` | `GET /?unexpected=1&x=test`, `GET /poem?foo=bar`, `GET /table?sort=desc`, `GET /about?id=99` | Status `200`; normal page content rendered; no `Traceback` / error leakage |
| `test_ac_12_1_trailing_slash_routes_resolve` | `FR-12` / `AC-12.1` | `GET /poem/`, `GET /table/`, `GET /about/` | Status `200` (not `404`) and renders the corresponding page |
| `test_sc_003_offline_no_external_assets` | `SC-003` / `A-07` | `GET` `/`, `/poem`, `/table`, `/about`, and `/static/style.css` | No external `http://` or `https://` asset references (fonts, scripts, CDNs) in HTML or CSS |

## Draft `pytest` Skeleton (For Review — Write to `tests/test_iteration1.py` After KT-1)

```python
from html.parser import HTMLParser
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
