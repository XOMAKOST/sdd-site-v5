# HTTP Routes Contract: Personal Card Website (Iteration 1)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 (Updated 2026-12-29) | **Status**: Ready for KT-1

## Endpoints

| Route | Trailing Slash | Allowed Methods | Response Status | Template Served | Requirements |
|---|---|---|---|---|---|
| `/` | N/A (root) | `GET` | `200 OK` | `templates/index.html` | `FR-01`–`FR-05`, `FR-13` |
| `/poem` | `/poem/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/poem.html` | `FR-01`–`FR-03`, `FR-05`, `FR-06`, `FR-12`, `FR-13` |
| `/table` | `/table/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/table.html` | `FR-01`–`FR-03`, `FR-05`, `FR-07`, `FR-12`, `FR-13` |
| `/about` | `/about/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/about.html` | `FR-01`–`FR-03`, `FR-05`, `FR-08`, `FR-12`, `FR-13` |
| `/static/style.css` | N/A | `GET` | `200 OK` | `static/style.css` | `FR-03`, `FR-07`, `FR-13` |

## Undesirable-Behavior & Error Contracts

| Condition | Example Request | Expected Status | Expected Behavior | Requirements |
|---|---|---|---|---|
| Unknown path | `GET /nonexistent`, `GET /a/b/c` | `404 Not Found` | Serves `templates/404.html` with Russian 404 error message and `<a href="/">` link back to Home | `FR-09`, `AC-09.1` |
| Unsupported HTTP method | `POST /`, `POST /poem`, `PUT /table`, `DELETE /about` | `405 Method Not Allowed` | Rejects request with status `405` and Russian error message; modifies nothing | `FR-10`, `AC-10.1` |
| Unexpected query parameters | `GET /?debug=1&x=abc`, `GET /table?foo=bar` | `200 OK` | Ignores unknown query parameters; serves normal page without error details | `FR-11`, `AC-11.1` |
| Trailing slash on subpages | `GET /poem/`, `GET /table/`, `GET /about/` | `200 OK` | Resolves directly to the intended page (not `404`) | `FR-12`, `AC-12.1` |

## Response Headers, Encoding & Operational Contract

- `Content-Type`: `text/html; charset=utf-8` for all HTML pages and error responses; `text/css; charset=utf-8` for `static/style.css`.
- No external `<script>`, `<link href="http...">`, or CDN imports anywhere in HTML/CSS (`A-07`, `SC-003`).
- Local launch via `python main.py` serves `GET /` on `http://localhost:5000` with HTTP `200 OK` in `< 5.0` seconds (`SC-003`).
