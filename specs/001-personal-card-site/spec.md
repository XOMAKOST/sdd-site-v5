# Feature Specification: Personal Card Website (Iteration 1, Variant 5)

**Feature Directory**: `specs/001-personal-card-site`

**Feature Branch**: `main`

**Created**: 2026-12-24

**Status**: Clarified (Ready for KT-1 Instructor Approval)

**Input**: Customer brief Part 1 ("Сайт-визитка", Iteration 1), Variant 5 appendix (Pushkin poem excerpt and merged-cell table schema), and customer answers to GitHub Issues #4 and #5.

## Clarifications

### Session 2026-12-24 & Customer Answers (Resolved Decisions)

- **S-01 (Site title)**: Site header title is set to `kutsenkoda_v5` (contains variant number `5`). *(Affects FR-01, AC-01.1)*
- **S-02 (About Me content)**: Confirmed by customer in Issue #5 — `Обо мне` displays `Куценко Дмитрий Андреевич`, `Вариант 5`, email `d.drakus42@gmail.com`, and Telegram `@pres_Kosti`; no interactive contact form is required. *(Affects FR-08, AC-08.1)*
- **S-03 (Poem heading & verbatim excerpt)**: Confirmed by customer in Issue #4 — a section heading (`Стихотворение`) above the fragment is permitted (`FR-03`), while the poem excerpt itself reproduces the literal rendered Variant 5 output verbatim (all original paragraph breaks, line breaks, spacing, leading comma, and trailing double dots `..`) without any author caption or poem title inside or above the excerpt block. *(Affects FR-03, FR-06, AC-06.1)*
- **S-04 (Active page indicator)**: Each page indicates the current section both by visually highlighting the matching navigation menu item **and** by showing the current section name in the browser tab title (e.g., `Таблица — kutsenkoda_v5`) and main section heading. *(Affects FR-03, AC-03.1)*
- **S-05 (Unknown page address)**: Confirmed by customer in Issue #5 — requesting a non-existent address shows a clear Russian 404 error message with a link back to the Home page. *(Affects FR-09, AC-09.1)*
- **S-06 (Home page greeting)**: Confirmed by customer in Issue #4 — the welcome greeting text on `Главная` is determined by the student. *(Affects FR-04, AC-04.1)*

### Resolved Customer Questions (GitHub Issues with Label `question`)

- **Issue [#4](https://github.com/XOMAKOST/sdd-site-v5/issues/4)** (`question`, answered): Customer confirmed that a section heading on `Стихотворение` is permitted, the poem fragment must match the rendered Variant 5 output verbatim, and the Home page greeting text is chosen by the student.
- **Issue [#5](https://github.com/XOMAKOST/sdd-site-v5/issues/5)** (`question`, answered): Customer confirmed that full name, variant number, and contact method(s) are sufficient on `Обо мне`, an interactive form is not required, and non-existent page addresses must show a clear 404 error message with a link to the Home page.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Navigate the Personal Website (Priority: P1)

As a site visitor, I want the website to open immediately on a welcoming Home page with a clear title showing variant number `5`, a navigation menu directly underneath it, and a clear visual indicator of the page I am currently viewing, so that I always know where I am and can move freely between all four pages.

**Why this priority**: Without landing on the Home page and navigating between pages with visible active-state feedback, none of the site content can be discovered or used.

**Independent Test**: Open the site entry address, confirm the greeting, header with variant number `5`, and four menu items appear, verify the Home item is highlighted, then click each menu item in turn and verify the corresponding page loads with its own menu item highlighted.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** a visitor opens the site entry address, **Then** the Home page loads immediately with a Russian welcome message, the site header containing variant number `5`, and the navigation menu directly beneath it showing `Главная`, `Стихотворение`, `Таблица`, and `Обо мне`.
2. **Given** the visitor is on any of the four pages, **When** the page is displayed, **Then** the navigation menu item matching the current page is visibly highlighted as active and the other three items are not marked active.
3. **Given** the visitor is on any page, **When** the visitor selects another item in the navigation menu, **Then** the selected page opens and displays the corresponding content with its menu item marked active.

---

### User Story 2 - View Variant 5 Poem and Table (Priority: P1)

As an instructor evaluating Variant 5, I want dedicated pages showing the Pushkin excerpt rendered exactly as specified in Variant 5 and the exact 4×4 merged-cell table from Variant 5, so that I can verify both required Variant 5 assignments directly in the browser.

**Why this priority**: The poem excerpt and the table schema are core Variant 5 deliverables explicitly required by the customer brief.

**Independent Test**: Navigate to `Стихотворение` and verify the section heading appears cleanly above the excerpt while every paragraph, line break, word, and punctuation mark inside the excerpt matches the Variant 5 rendered output; navigate to `Таблица` and verify the 4-column by 4-row grid contains numbered cells `1`–`9` with the exact required spans.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** the visitor opens the `Стихотворение` page, **Then** the page displays the `Стихотворение` section heading and, below it, the Pushkin excerpt across three paragraphs with exact wording, line breaks, and punctuation matching the Variant 5 rendered specification.
2. **Given** the site is running, **When** the visitor opens the `Таблица` page, **Then** the page displays a 4-column by 4-row bordered table containing cells `1` through `9` with the exact cell spans defined in Variant 5.

---

### User Story 3 - View Owner Information and Contact Details (Priority: P2)

As a site visitor, I want to open an "About Me" page to learn who owns the website and how to contact them.

**Why this priority**: Required by the brief, secondary only to core navigation and Variant 5 assignment pages because visitors can still view the Home, Poem, and Table pages independently.

**Independent Test**: Navigate to `Обо мне` and confirm that identifying owner information (name and variant) and contact methods are displayed cleanly without an interactive form.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** the visitor opens the `Обо мне` page, **Then** the page displays the site owner's full name, variant number, and contact methods.

---

### User Story 4 - Handle Invalid Requests and Narrow Windows Gracefully (Priority: P2)

As a site visitor, I want clear and safe responses if I mistype a page address, append unexpected address parameters, follow a trailing-slash address, attempt an unsupported write action, or resize the browser window, so that I never see broken technical output or unreadable overlapping content and can easily return to the site.

**Why this priority**: Protects usability and satisfies mandatory undesirable-behavior coverage (`If ..., then ...` requirements) as well as responsive readability across window sizes.

**Independent Test**: Request a non-existent page address, send an unsupported write action to a read-only page, append an unknown parameter to a valid page address, request a valid page with a trailing slash, and narrow the browser window down to 360 px; verify each behaves cleanly.

**Acceptance Scenarios**:

1. **Given** the site is running, **When** a visitor requests a page address that does not exist, **Then** the system displays a Russian not-found error page with a clear 404 error message and a link to return to the Home page.
2. **Given** the site is running, **When** a visitor submits an unsupported write action to a read-only informational page, **Then** the system rejects the action with a method-not-allowed error state without modifying any content.
3. **Given** the site is running, **When** a visitor opens a valid page with unexpected extra address parameters, **Then** the page loads normally without errors and displays the standard page content.
4. **Given** the site is running, **When** a visitor opens a valid page address with a trailing slash, **Then** the visitor is taken to that intended page rather than seeing a not-found error.
5. **Given** the site is running, **When** a visitor narrows the browser window down to 360 px wide, **Then** the site title, navigation menu, main content, and 4-column table remain readable without overlapping elements or clipped text.

---

### Edge Cases

- What happens when a visitor opens a completely unknown or deeply nested non-existent page address? Handled by `FR-09` (Russian not-found error page, clear 404 message, link back to Home).
- What happens when a visitor attempts an unsupported write action (for example, submitting form data) against any of the four read-only pages? Handled by `FR-10` (rejected with method-not-allowed error state).
- What happens when a visitor appends arbitrary or empty extra parameters to a valid page address? Handled by `FR-11` (ignored cleanly, normal page shown).
- What happens when a visitor enters a valid subpage address with a trailing slash? Handled by `FR-12` (resolves to the intended page without returning a not-found error).
- What happens when the browser window is narrow (down to 360 px) or wide (1280+ px)? Handled by `FR-13` (navigation items wrap cleanly without overlapping the site title, text does not clip, and the 4-column table stays readable without breaking page layout).
- What happens when the poem excerpt contains non-ASCII Cyrillic characters and unusual punctuation (`..`, leading comma on a line)? All Cyrillic characters and punctuation marks must be preserved and displayed verbatim without distortion or replacement symbols.

## Requirements *(mandatory)*

### Functional Requirements *(EARS Format)*

- **FR-01**: The system shall display a prominent site header showing the exact site title `kutsenkoda_v5` (containing variant number `5`) on every main page.
- **FR-02**: The system shall display a navigation menu directly beneath the site header on every main page containing exactly four items in order: `Главная`, `Стихотворение`, `Таблица`, and `Обо мне`.
- **FR-03**: While a visitor is viewing any of the four main pages (including `Стихотворение`), the system shall indicate the current page both by visually marking the corresponding navigation menu item as active (leaving the other three items unmarked) and by including the current page name in the browser tab title and main section heading.
- **FR-04**: When a visitor opens the site entry address, the system shall immediately display the Home page containing a student-defined welcoming Russian greeting.
- **FR-05**: When a visitor selects any navigation menu item, the system shall open the corresponding page (`Главная`, `Стихотворение`, `Таблица`, or `Обо мне`).
- **FR-06**: When a visitor opens the `Стихотворение` page, below the page's section heading (`FR-03`), the system shall display the Variant 5 Pushkin excerpt verbatim with exact rendered paragraphs, line breaks, words, spacing, and punctuation, without adding an author caption or poem title inside or above the excerpt block:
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
- **FR-09**: If a visitor requests a page address that does not exist, then the system shall display a Russian not-found error page with a clear 404 error message and provide a link back to the Home page.
- **FR-10**: If a visitor sends an unsupported write action to any of the four informational pages, then the system shall reject the request with a method-not-allowed error state without modifying any content.
- **FR-11**: If a visitor accesses a valid page address with unexpected extra address parameters, then the system shall ignore the unknown parameters and display the requested page normally without exposing internal error details.
- **FR-12**: If a visitor accesses a valid page address using a trailing-slash variant, then the system shall resolve the visitor to the intended page rather than returning a not-found error.
- **FR-13**: While a visitor views any of the four main pages in a narrowed browser window (down to 360 px width), the system shall keep the site header, navigation menu items, text content, and 4-column table readable without overlapping elements or clipped text.

### Acceptance Criteria

- **AC-01.1** (`FR-01`): **Given** the site is running, **When** a visitor opens any of the four main pages, **Then** a prominent header is displayed showing the exact title `kutsenkoda_v5`.
- **AC-02.1** (`FR-02`): **Given** the site is running, **When** a visitor opens any of the four main pages, **Then** a navigation menu appears directly below the header containing `Главная`, `Стихотворение`, `Таблица`, and `Обо мне` in that exact order.
- **AC-03.1** (`FR-03`): **Given** the site is running, **When** a visitor views each of the four main pages in turn, **Then** on each page exactly one navigation item—the item matching that page—is visibly marked as active, and both the browser tab title (e.g., `Таблица — kutsenkoda_v5`) and the main section heading identify the current page.
- **AC-04.1** (`FR-04`): **Given** the site is running, **When** a visitor opens the site entry address, **Then** the Home page opens normally and displays a non-empty Russian welcome greeting.
- **AC-05.1** (`FR-05`): **Given** a visitor is on the Home page, **When** the visitor clicks each navigation item (`Стихотворение`, `Таблица`, `Обо мне`, and back to `Главная`), **Then** each click opens the corresponding page cleanly.
- **AC-06.1** (`FR-06`): **Given** the site is running, **When** a visitor opens the `Стихотворение` page, **Then** below the `Стихотворение` section heading (`FR-03`), the poem excerpt area displays only the three paragraphs with exact line breaks/punctuation of the Variant 5 Pushkin excerpt (including `..` at the end and the leading comma before `парадоксов друг`), without any author caption or poem title inside or above the excerpt block.
- **AC-07.1** (`FR-07`): **Given** the site is running, **When** a visitor opens the `Таблица` page, **Then** the table contains exactly 9 numbered cells (`1`–`9`) arranged in a 4-column by 4-row layout where cell `1` spans 3 rows in column 1, cell `3` spans 2 columns and 3 rows across columns 3–4, cells `2`, `4`, `5` stack vertically in column 2, and cells `6`, `7`, `8`, `9` fill row 4 with visible borders.
- **AC-08.1** (`FR-08`): **Given** the site is running, **When** a visitor opens the `Обо мне` page, **Then** the page opens normally and displays `Куценко Дмитрий Андреевич`, `Вариант 5`, email `d.drakus42@gmail.com`, and Telegram `@pres_Kosti`.
- **AC-09.1** (`FR-09`): **Given** the site is running, **When** a visitor requests a non-existent page address, **Then** the system displays a Russian not-found error page containing a clear 404 error message and a working link back to the Home page.
- **AC-10.1** (`FR-10`): **Given** the site is running, **When** a visitor sends an unsupported write action to any of the four informational pages, **Then** the system rejects the request with a method-not-allowed error response without modifying content.
- **AC-11.1** (`FR-11`): **Given** the site is running, **When** a visitor opens a valid page with unexpected extra address parameters, **Then** the system displays the normal page content cleanly without internal error details.
- **AC-12.1** (`FR-12`): **Given** the site is running, **When** a visitor requests a valid subpage address with a trailing slash, **Then** the system directs the visitor to the intended page rather than a not-found error.
- **AC-13.1** (`FR-13`): **Given** the site is running, **When** a visitor narrows the browser viewport down to 360 px on any main page, **Then** navigation items wrap or reflow without overlapping the site header, text fits within the viewport without clipping, and the 4-column table stays readable (with horizontal scrolling confined to the table area if narrower than the table).

### Key Entities

*Iteration 1 serves static informational pages and does not store or manipulate user-created records.*

- **Page**: One of four informational views (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`), each with a navigation label, active state, section heading, and static content.
- **Navigation Menu**: Ordered list of links to the four pages displayed consistently beneath the site header.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the four main pages (`Главная`, `Стихотворение`, `Таблица`, `Обо мне`) are reachable directly from the navigation menu in one click.
- **SC-002**: 100% of the 13 functional requirements (`FR-01`–`FR-13`) have at least one passing automated acceptance verification after implementation.
- **SC-003**: When the website is started locally, the Home page becomes reachable in a browser in under 5.0 seconds from launch (verified by measuring startup-to-first-response time), and 100% of pages operate with zero external network dependencies.
- **SC-004**: On the `Таблица` page, all 9 cells and their row/column spans match the Variant 5 diagram with zero missing, duplicate, or misaligned cells.
- **SC-005**: On the `Стихотворение` page, 100% of words, paragraph breaks, line breaks, and punctuation marks inside the excerpt block match the browser-rendered Variant 5 excerpt.
- **SC-006**: Across viewport widths from 360 px to 1280+ px, 100% of main pages display readable text, navigation, and table cells with zero overlapping elements and zero clipped content.

## Out of Scope (Iteration 1)

- Persistent footer with developer details pinned to the bottom of short pages (reserved for Iteration 2 change request).
- Variant 5 domain data management section ("Библиотека кафедры"), persistent data storage, adding/listing/deleting/filtering/grouping/sorting records (reserved for Iteration 3 change request).
- User registration, login, authentication, or access control.
- Interactive contact forms, email delivery, or feedback storage (explicitly excluded per customer response to Issue #5).
- External third-party services, analytics, or paid tools.
- Containerized packaging/deployment (deferred to a later stage).

## Assumptions

- **A-01**: All user-visible text (site title, navigation labels, welcome greeting, headings, About Me content, and error messages) is written in Russian to match the customer brief.
- **A-02**: The site header uses the exact title `kutsenkoda_v5` (per student decision `S-01`).
- **A-03**: The website runs locally for single-user evaluation in a web browser.
- **A-04**: Public owner details and contact methods on the `Обо мне` page (`Куценко Дмитрий Андреевич`, `Вариант 5`, `d.drakus42@gmail.com`, `@pres_Kosti`) are explicitly approved by the student (`S-02`) and confirmed sufficient by the customer (Issue #5).
- **A-05**: The `Стихотворение` page includes the section heading `Стихотворение` above the excerpt (`Issue #4`, `FR-03`) and reproduces the rendered Variant 5 excerpt verbatim below it, including mid-sentence paragraph breaks, the leading comma before `парадоксов друг`, and double dots `..`, with no author caption or poem title inside or above the excerpt block (`S-03`).
- **A-06**: The `Таблица` page displays visible cell borders and readable spacing so all 9 numbered cells and merged regions are immediately obvious visually.
- **A-07**: All pages work completely offline with zero external internet dependencies.
- **A-08**: The `Главная` page welcome greeting is written by the student (`Issue #4`, `S-06`) as a brief Russian introduction explaining the four sections of the personal card website (`FR-04`).
- **A-09**: Unknown page addresses return a Russian 404 error page with a link back to Home (`Issue #5`, `S-05`), and the active page indicator combines highlighted menu styling with the current section name in the browser tab title and main section heading (`S-04`).
