# Data Model: Personal Card Website (Iteration 1, Variant 5)

**Feature**: `specs/001-personal-card-site` | **Date**: 2026-12-24 (Updated 2026-12-29) | **Status**: Ready for KT-1

> Iteration 1 serves static informational pages only; no database or persistent mutable entities exist yet (SQLite `database.db` is introduced in Iteration 3). The structures below model the static UI and content elements verified by acceptance tests.

## Logical Entities

### 1. Page (Static HTML Document)
- **Fields**:
  - `slug`: `"index" | "poem" | "table" | "about"`
  - `url_path`: `"/" | "/poem" | "/table" | "/about"`
  - `nav_label`: `"Главная" | "Стихотворение" | "Таблица" | "Обо мне"`
  - `tab_title`: `"<nav_label> — kutsenkoda_v5"`
  - `site_title`: `"kutsenkoda_v5"` (constant across all pages, `FR-01`)
  - `heading`: `<h1><nav_label></h1>` (`FR-03`, `S-04`, confirmed for `Стихотворение` in Issue #4)
  - `template_file`: `"templates/<slug>.html"`
- **Validation Rules**:
  - Exactly one navigation item per page has `class="active"` and `aria-current="page"`; the remaining three have neither.
  - Every page includes `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
  - All files encoded in UTF-8 without external network assets.

### 2. NavigationMenu
- **Items (ordered, `FR-02`)**:
  1. `{ label: "Главная", href: "/" }`
  2. `{ label: "Стихотворение", href: "/poem" }`
  3. `{ label: "Таблица", href: "/table" }`
  4. `{ label: "Обо мне", href: "/about" }`
- **Placement**: Rendered directly beneath `<header>` containing `kutsenkoda_v5` on every main page; wraps cleanly on narrow viewports (`FR-13`).

### 3. PoemExcerpt (Variant 5, `FR-06`)
Located directly below `<h1>Стихотворение</h1>` inside `<section class="poem-excerpt">` in `templates/poem.html`:
- Paragraph 1 (`<p>`): `О сколько нам открытий чудных<br>\nГотовят просвещенья`
- Paragraph 2 (`<p>`): `дух\nИ опыт, сын ошибок <br>трудных,\nИ гений<br>, парадоксов друг,\nИ случай,`
- Paragraph 3 (`<p>`): ` бог изобретатель..`
- **Constraint**: Section heading `<h1>Стихотворение</h1>` is permitted above the section (`Issue #4`, `FR-03`), while `<section class="poem-excerpt">` itself contains **no** author caption and **no** poem title (`S-03`, `FR-06`).

### 4. TableSchema (Variant 5, `FR-07`)
4-column × 4-row grid with 9 numbered cells (`1`–`9`), wrapped in `<div class="table-wrapper">` for narrow-viewport readability (`FR-13`):

| Row | Cells in HTML `<tr>` | Logical Grid Coverage (`c1..c4`) |
|---|---|---|
| Row 1 | `<td rowspan="3">1</td>`, `<td>2</td>`, `<td colspan="2" rowspan="3">3</td>` | `1`, `2`, `3`, `3` |
| Row 2 | `<td>4</td>` | `1`, `4`, `3`, `3` |
| Row 3 | `<td>5</td>` | `1`, `5`, `3`, `3` |
| Row 4 | `<td>6</td>`, `<td>7</td>`, `<td>8</td>`, `<td>9</td>` | `6`, `7`, `8`, `9` |

### 5. OwnerProfile (`Обо мне`, `FR-08`, Issue #5)
- `full_name`: `Куценко Дмитрий Андреевич`
- `variant`: `Вариант 5`
- `email`: `d.drakus42@gmail.com`
- `telegram`: `@pres_Kosti`
