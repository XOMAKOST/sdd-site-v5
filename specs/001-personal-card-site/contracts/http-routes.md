# HTTP Routes Contract: Personal Card Website (Iteration 1)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 | **Status**: Draft

## Endpoints

| Route | Trailing Slash | Allowed Methods | Response Status | Template Served | Requirements |
|---|---|---|---|---|---|
| `/` | N/A (root) | `GET` | `200 OK` | `templates/index.html` | `FR-01`–`FR-05` |
| `/poem` | `/poem/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/poem.html` | `FR-01`–`FR-03`, `FR-05`, `FR-06`, `FR-12` |
| `/table` | `/table/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/table.html` | `FR-01`–`FR-03`, `FR-05`, `FR-07`, `FR-12` |
| `/about` | `/about/` (`strict_slashes=False`) | `GET` | `200 OK` | `templates/about.html` | `FR-01`–`FR-03`, `FR-05`, `FR-08`, `FR-12` |
| `/static/style.css` | N/A | `GET` | `200 OK` | `static/style.css` | `FR-03`, `FR-07` |

## Undesirable-Behavior & Error Contracts

| Condition | Example Request | Expected Status | Expected Behavior | Requirements |
|---|---|---|---|---|
| Unknown path | `GET /nonexistent`, `GET /a/b/c` | `404 Not Found` | Serves `templates/404.html` with Russian error message and `<a href="/">` link back to Home | `FR-09`, `AC-09.1` |
| Unsupported HTTP method | `POST /`, `POST /poem`, `PUT /table`, `DELETE /about` | `405 Method Not Allowed` | Rejects request with status `405` and Russian error message; modifies nothing | `FR-10`, `AC-10.1` |
| Unexpected query parameters | `GET /?debug=1&x=abc`, `GET /table?foo=bar` | `200 OK` | Ignores unknown query parameters; serves normal page without error details | `FR-11`, `AC-11.1` |
| Trailing slash on subpages | `GET /poem/`, `GET /table/`, `GET /about/` | `200 OK` | Resolves directly to the intended page (not `404`) | `FR-12`, `AC-12.1` |

## Response Headers & Encoding

- `Content-Type`: `text/html; charset=utf-8` for all HTML pages and error responses.
- No external `<script>`, `<link href="http...">`, or CDN imports anywhere in HTML/CSS (`A-07`).
