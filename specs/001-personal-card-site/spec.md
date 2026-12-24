# Feature Specification: Personal Card Website (Iteration 1, Variant 5)

**Feature Directory**: `specs/001-personal-card-site`

**Feature Branch**: `main`

**Created**: 2026-12-24

**Status**: Draft (Pending Clarification & KT-1 Approval)

**Input**: Customer brief Part 1 ("Сайт-визитка", Iteration 1) and Variant 5 appendix (Pushkin poem excerpt and merged-cell table schema).

## Clarifications

### Session 2026-12-24 (Resolved Decisions & Open Customer Issues)

- **S-01 (Site title)**: Site header title is set to `kutsenkoda_v5` (contains variant number `5`). *(Affects FR-01, AC-01.1)*
- **S-02 (About Me content)**: The `Обо мне` page is retained per customer brief and displays `Куценко Дмитрий Андреевич`, `Вариант 5`, email `d.drakus42@gmail.com`, and Telegram `@pres_Kosti`. *(Affects FR-08, AC-08.1)*
- **S-03 (Poem rendering — settled)**: The `Стихотворение` page displays **only** the literal rendered Variant 5 excerpt with all original paragraph breaks, line breaks, spacing, leading comma, and trailing double dots `..`, with **no** author caption or extra title above the fragment. *(Affects FR-06, AC-06.1)*
- **S-04 (Active page indicator)**: Each page indicates the current section both by visually highlighting the matching navigation menu item **and** by showing the current section name in the browser tab title (e.g., `Таблица — kutsenkoda_v5`) and page heading. *(Affects FR-03, AC-03.1)*
- **S-05 (Unknown page address)**: Requesting a non-existent address shows a dedicated Russian 404 error page with a link back to the Home page. *(Affects FR-09, AC-09.1)*

### Open Customer Questions (GitHub Issues with Label `question`)

- **Issue [#4](https://github.com/XOMAKOST/sdd-site-v5/issues/4)** (`question`, open): Clarify whether the `Стихотворение` page may display a section heading above the Pushkin excerpt alongside the active nav/tab indicator (`FR-03`, `FR-06`) and whether any specific greeting content is required on `Главная` (`FR-04`).
- **Issue [#5](https://github.com/XOMAKOST/sdd-site-v5/issues/5)** (`question`, open): Clarify the minimum required fields/contacts on `Обо мне` (`FR-08`) and confirm the Russian 404 error page with a return link to Home for unknown URLs (`FR-09`).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Navigate the Personal Website (Priority: P1)

As a site visitor, I want the website to open immediately on a welcoming Home page with a clear title showing variant number `5`, a navigation menu directly underneath it, and a clear visual indicator of the page I am currently viewing, so that I always know where I am and can move freely between all four pages.

**Why this priority**: Without landing on the Home page and navigating between pages with visible active-state feedback, none of the site content can be discovered or used.

**Independent Test**: Open the site entry address, confirm the greeting, header with variant number `5`, and four menu items appear, verify the Home item is highlighted, then click each menu item in turn and verify the corresponding page loads with its own menu item highlighted.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** a visitor opens the site entry address, **Then** the Home page loads immediately with a greeting message, the site header containing variant number `5`, and the navigation menu directly beneath it showing `Главная`, `Стихотворение`, `Таблица`, and `Обо мне`.
2. **Given** the visitor is on any of the four pages, **When** the page is displayed, **Then** the navigation menu item matching the current page is visibly highlighted as active and the other three items are not marked active.
3. **Given** the visitor is on any page, **When** the visitor selects another item in the navigation menu, **Then** the selected page opens and displays the corresponding content with its menu item marked active.

---

### User Story 2 - View Variant 5 Poem and Table (Priority: P1)

As an instructor evaluating Variant 5, I want dedicated pages showing the Pushkin excerpt rendered exactly as specified in Variant 5 and the exact 4×4 merged-cell table from Variant 5, so that I can verify both required Variant 5 assignments directly in the browser.

**Why this priority**: The poem excerpt and the table schema are core Variant 5 deliverables explicitly required by the customer brief.

**Independent Test**: Navigate to `Стихотворение` and verify every paragraph, line break, word, and punctuation mark matches the Variant 5 rendered output; navigate to `Таблица` and verify the 4-column by 4-row grid contains numbered cells `1`–`9` with the exact required spans.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** the visitor opens the `Стихотворение` page, **Then** the page displays the Pushkin excerpt across three paragraphs with exact wording, line breaks, and punctuation matching the Variant 5 rendered specification.
2. **Given** the site is running, **When** the visitor opens the `Таблица` page, **Then** the page displays a 4-column by 4-row bordered table containing cells `1` through `9` with the exact cell spans defined in Variant 5.

---

### User Story 3 - View Owner Information and Contact Details (Priority: P2)

As a site visitor, I want to open an "About Me" page to learn who owns the website and how to contact them.

**Why this priority**: Required by the brief, secondary only to core navigation and Variant 5 assignment pages because visitors can still view the Home, Poem, and Table pages independently.

**Independent Test**: Navigate to `Обо мне` and confirm that both identifying owner information and at least one contact method are displayed cleanly.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** the visitor opens the `Обо мне` page, **Then** the page displays the site owner's identifying description and at least one contact method.

---

### User Story 4 - Handle Invalid Requests Gracefully (Priority: P2)

As a site visitor, I want clear and safe responses if I mistype a page address, add unexpected query parameters, follow a trailing-slash address, or attempt an unsupported action, so that I never see broken technical output and can easily return to the site.

**Why this priority**: Protects usability and satisfies mandatory undesirable-behavior coverage (`If ..., then ...` requirements).

**Independent Test**: Request a non-existent page address, send an unsupported write action to a read-only page, append an unknown query parameter to a valid page, and request a valid page with a trailing slash; verify each returns the expected safe response.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** a visitor requests a page address that does not exist, **Then** the system returns a not-found error state (status 404) displaying a clear Russian message and navigation to return to the Home page.
2. **Given** the site is running, **When** a visitor submits an unsupported write action to a read-only informational page, **Then** the system rejects the action with a method-not-allowed error state (status 405).
3. **Given** the site is running, **When** a visitor opens a valid page with unknown extra query parameters, **Then** the page loads normally without errors and displays the standard page content.
4. **Given** the site is running, **When** a visitor opens a valid page address with a trailing slash, **Then** the visitor is taken to that intended page rather than seeing a not-found error.

---

### Edge Cases

- What happens when a visitor opens a completely unknown or deeply nested non-existent page address? Handled by `FR-09` (status 404, Russian error message, way back to Home).
- What happens when a visitor attempts an unsupported write action (for example, submitting form data) against any of the four read-only pages? Handled by `FR-10` (status 405).
- What happens when a visitor appends arbitrary or empty query parameters to a valid page address? Handled by `FR-11` (ignored cleanly, normal page shown).
- What happens when a visitor enters a valid subpage address with a trailing slash? Handled by `FR-12` (resolves to the intended page without returning 404).
- What happens when the browser window is narrow or wide (e.g., laptop vs split-screen editor)? Navigation items and the 4-column table remain readable and do not overlap the site title.
- What happens when the poem excerpt contains non-ASCII Cyrillic characters and unusual punctuation (`..`, leading comma on a line)? Characters must be preserved verbatim using UTF-8 text encoding.

## Requirements *(mandatory)*

### Functional Requirements *(EARS Format)*

- **FR-01**: The system shall display a prominent site header showing the exact site title `kutsenkoda_v5` (containing variant number `5`) on every main page.
- **FR-02**: The system shall display a navigation menu directly beneath the site header on every main page containing exactly four items in order: `Главная`, `Стихотворение`, `Таблица`, and `Обо мне`.
- **FR-03**: While a visitor is viewing one of the four main pages, the system shall indicate the current page both by visually marking the corresponding navigation menu item as active (leaving the other three items unmarked) and by including the current page name in the browser tab title and main page heading.
- **FR-04**: When a visitor opens the site entry address, the system shall immediately display the Home page containing a welcoming greeting.
- **FR-05**: When a visitor selects any navigation menu item, the system shall open the corresponding page (`Главная`, `Стихотворение`, `Таблица`, or `Обо мне`).
- **FR-06**: When a visitor opens the `Стихотворение` page, the system shall display **only** the Variant 5 Pushkin excerpt with exact rendered paragraphs, line breaks, words, spacing, and punctuation (no author caption or extra title above the excerpt):
  - Paragraph 1, line 1: `О сколько нам открытий чудных`
  - Paragraph 1, line 2: `Готовят просвещенья`
  - Paragraph 2, line 1: `дух И опыт, сын ошибок`
  - Paragraph 2, line 2: `трудных, И гений`
  - Paragraph 2, line 3: `, парадоксов друг, И случай,`
  - Paragraph 3, line 1: `бог изобретатель..`
- **FR-07**: When a visitor opens the `Таблица` page, the system shall display the Variant 5 table as a 4-column by 4-row grid with visible cell borders and 9 numbered cells (`1` through `9`) arranged as follows:
  - Cell `1`: column 1, spanning rows 1–3
  - Cell `2`: column 2, row 1
  - Cell `3`: columns 3–4, spanning rows 1–3
  - Cell `4`: column 2, row 2
  - Cell `5`: column 2, row 3
  - Cell `6`: column 1, row 4
  - Cell `7`: column 2, row 4
  - Cell `8`: column 3, row 4
  - Cell `9`: column 4, row 4
- **FR-08**: When a visitor opens the `Обо мне` page, the system shall display the site owner's identifying information (`Куценко Дмитрий Андреевич`, `Вариант 5`) and contact methods (`d.drakus42@gmail.com` and Telegram `@pres_Kosti`).
- **FR-09**: If a visitor requests a page address that does not exist, then the system shall return a not-found error state (status 404), display a clear Russian error message, and provide navigation back to the Home page.
- **FR-10**: If a visitor sends an unsupported write action to any of the four informational pages, then the system shall reject the request with a method-not-allowed error state (status 405) without modifying any content.
- **FR-11**: If a visitor accesses a valid page address with unknown extra query parameters, then the system shall ignore the unknown parameters and display the requested page normally without exposing internal error details.
- **FR-12**: If a visitor accesses a valid page address using a trailing-slash variant, then the system shall resolve the visitor to the intended page rather than returning a not-found error.

### Acceptance Criteria

- **AC-01.1** (`FR-01`): **Given** the site is running, **When** a visitor opens any of the four main pages, **Then** a prominent header is displayed showing the exact title `kutsenkoda_v5`.
- **AC-02.1** (`FR-02`): **Given** the site is running, **When** a visitor opens any of the four main pages, **Then** a navigation menu appears directly below the header containing `Главная`, `Стихотворение`, `Таблица`, and `Обо мне` in that exact order.
- **AC-03.1** (`FR-03`): **Given** the site is running, **When** a visitor views each of the four main pages in turn, **Then** on each page exactly one navigation item—the item matching that page—is visibly marked as active, and both the browser tab title (e.g., `Таблица — kutsenkoda_v5`) and page heading identify the current page.
- **AC-04.1** (`FR-04`): **Given** the site is running, **When** a visitor opens the site entry address, **Then** the Home page is returned successfully (status 200) and displays a Russian welcome greeting.
- **AC-05.1** (`FR-05`): **Given** a visitor is on the Home page, **When** the visitor clicks each navigation item (`Стихотворение`, `Таблица`, `Обо мне`, and back to `Главная`), **Then** each click loads the corresponding page successfully (status 200).
- **AC-06.1** (`FR-06`): **Given** the site is running, **When** a visitor opens the `Стихотворение` page, **Then** the page displays **only** the three paragraphs with exact line breaks/punctuation of the Variant 5 Pushkin excerpt (including `..` at the end and the leading comma before `парадоксов друг`), without any author caption or extra title above it.
- **AC-07.1** (`FR-07`): **Given** the site is running, **When** a visitor opens the `Таблица` page, **Then** the table contains exactly 9 numbered cells (`1`–`9`) arranged in a 4-column by 4-row layout where cell `1` spans 3 rows in column 1, cell `3` spans 2 columns and 3 rows across columns 3–4, cells `2`, `4`, `5` stack vertically in column 2, and cells `6`, `7`, `8`, `9` fill row 4.
- **AC-08.1** (`FR-08`): **Given** the site is running, **When** a visitor opens the `Обо мне` page, **Then** the page loads successfully (status 200) and displays `Куценко Дмитрий Андреевич`, `Вариант 5`, email `d.drakus42@gmail.com`, and Telegram `@pres_Kosti`.
- **AC-09.1** (`FR-09`): **Given** the site is running, **When** a visitor requests a non-existent page address, **Then** the system responds with status 404, displays a clear Russian error message, and includes a link back to the Home page.
- **AC-10.1** (`FR-10`): **Given** the site is running, **When** a visitor sends an unsupported write action to any of the four informational pages, **Then** the system responds with status 405.
- **AC-11.1** (`FR-11`): **Given** the site is running, **When** a visitor opens a valid page with unexpected query parameters, **Then** the system responds with status 200 and displays the normal page content without error details.
- **AC-12.1** (`FR-12`): **Given** the site is running, **When** a visitor requests a valid subpage address with a trailing slash, **Then** the system directs the visitor to the intended page (not a 404 error).

### Key Entities

*Iteration 1 serves static informational pages and does not store or manipulate user-created records.*

- **Page**: One of four informational views (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), each with a navigation label, active state, heading, and static content.
- **Navigation Menu**: Ordered list of links to the four pages displayed consistently beneath the site header.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the four main pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`) are reachable directly from the navigation menu in one click.
- **SC-002**: 100% of the 12 functional requirements (`FR-01`–`FR-12`) have at least one passing automated acceptance verification after implementation.
- **SC-003**: A visitor can start the website locally with a single command and reach the Home page in a browser in under 5 seconds with zero external network dependencies.
- **SC-004**: On the `Таблица` page, all 9 cells and their row/column spans match the Variant 5 diagram with zero missing, duplicate, or misaligned cells.
- **SC-005**: On the `Стихотворение` page, 100% of words, paragraph breaks, line breaks, and punctuation marks match the browser-rendered Variant 5 excerpt.

## Out of Scope (Iteration 1)

- Centralizing the shared header and menu into a single reusable layout across all pages (reserved for Iteration 2 change request).
- Persistent footer with developer details pinned to the bottom of short pages (reserved for Iteration 2 change request).
- Variant 5 domain data management section ("Библиотека кафедры"), storage creation from scratch, adding/listing/deleting/filtering/grouping/sorting records (reserved for Iteration 3 change request).
- User registration, login, authentication, or access control.
- Interactive contact forms, email delivery, or feedback storage.
- External third-party services, analytics, or paid tools.
- Containerized packaging/deployment (deferred to a later stage).

## Assumptions

- **A-01**: All user-visible text (site title, navigation labels, welcome greeting, headings, About Me content, and error messages) is written in Russian to match the customer brief.
- **A-02**: The site header uses the exact title `kutsenkoda_v5` (per student decision `S-01`).
- **A-03**: The website runs locally and is launched using a single command (exact command and local address are governed by `.specify/memory/constitution.md`).
- **A-04**: Public owner details and contact methods on the `Обо мне` page (`Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, `@pres_Kosti`) are explicitly approved by the student (`S-02`).
- **A-05**: The `Стихотворение` page reproduces the exact rendered appearance of the Variant 5 source excerpt verbatim, including mid-sentence paragraph breaks, the leading comma before `парадоксов друг`, and double dots `..`, with no author caption or extra title (`S-03`).
- **A-06**: The `Таблица` page displays cell borders and readable spacing so all 9 numbered cells and merged regions are immediately obvious visually.
- **A-07**: All pages work completely offline with zero external resources (no external fonts, images, or scripts).
- **A-08**: The site header and navigation menu are self-contained per page in Iteration 1; unifying them into a single shared layout is intentionally deferred to Iteration 2.
- **A-09**: Unknown page addresses return a dedicated Russian 404 error page with a link back to the Home page (`S-05`), and the active page indicator combines highlighted menu styling with the current section name in the browser tab title and page heading (`S-04`).
