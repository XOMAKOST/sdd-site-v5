# SDD Site (Variant 5) Constitution

## Core Principles

### I. Specification as Source of Truth
All product behavior MUST be defined in `spec.md` before any implementation code is written. Each specification MUST describe *what* is built and *why* from the user's perspective, using prioritized user stories (`P1`, `P2`, `P3`), EARS-formatted functional requirements (`FR-xx`), testable acceptance criteria (`AC-xx.y`), explicit undesirable-behavior cases (`If ..., then ...`), `Out of Scope`, and `Assumptions`. `spec.md` MUST remain completely free of technology choices (no library names, SQL schemas, HTTP routes, or template engines). Modifying code to bypass `spec.md` is strictly prohibited.

### II. Human-in-the-Loop & Clarifications
The user owns product intent, requirement decisions, and gate approvals; the AI agent acts as executor within approved artifacts. Ambiguities in the customer brief MUST be identified through structured clarification rounds (`speckit-clarify`). Requirement questions that cannot be answered from the brief MUST NOT be invented on the customer's behalf; they MUST be filed as GitHub Issues with the `question` label (at least 2 meaningful questions per iteration). Customer answers are the sole authoritative source for missing requirements; any self-made decisions MUST be recorded as explicit `Assumptions` in `spec.md` and `README.md`.

### III. Traceability & Test-First Verification
Every requirement MUST be verifiable and traceable end-to-end: `FR-xx` → `T-yy` in `tasks.md` → Git commit → `pytest` test (`test_ac_xx_y_...`) → traceability matrix in `README.md`. Implementation MUST use `pytest` from the repository root with Flask's test client and a temporary database copy (never the working `database.db`). Every acceptance criterion—including undesirable-behavior requirements—MUST have at least one passing test. Tests from previous iterations MUST NOT be deleted; when a requirement changes, its tests MUST be updated alongside it.

### IV. Task Isolation & Session Discipline
Plans MUST be decomposed into thin vertical slices (`tasks.md`) sized to fit a single focused session per task, with explicit requirement references and dependencies. An agent MUST NOT report a task as complete without executing `pytest` and showing actual passing test output.

### V. Language & Artifact Separation
The AI agent MUST ALWAYS communicate with the user in **Russian** across every session and every new thread. All SDD and project governance artifacts (`constitution.md`, `spec.md`, `plan.md`, `tasks.md`, `AGENTS.md`, `README.md`) MUST be written in **English** for clarity and token efficiency. All Git commit messages MUST be written in **Russian** and follow task/CR prefixes.

## Technical Constraints & Architecture

The following customer-mandated technical constraints apply without exception and MUST NOT leak into `spec.md`:

- **Project Variant**: Variant `N = 5` (applied to the Iteration 1 poem/table and Iteration 3 domain `5 mod 12 = 5`).
- **Language & Server**: Python 3.12+ with Flask. The site MUST start via `python main.py` and be served at `http://localhost:5000` (from Iteration 1).
- **File Structure**: Server code MUST reside in `main.py` at the repository root; HTML files MUST reside in `templates/`; CSS files MUST reside in `static/` (from Iteration 1).
- **Templating**: Iteration 1 MUST use plain static HTML without Jinja2 template inheritance. Iteration 2 and onward MUST use Jinja2 templates inheriting from a shared base template.
- **Data Storage (Iteration 3+)**: SQLite stored in `database.db` next to `main.py`. Tables MUST be created via explicit SQL statements. All database queries MUST execute via `sqlite3` cursor `cur.execute()` without an ORM, and all form/user values MUST be passed strictly as parameterized query arguments.
- **Testing**: `pytest`, executed via `pytest` from the repository root (from Iteration 1).
- **Prohibitions**: Frontend frameworks (React, Vue, etc.), paid external services, and any passwords, API keys, or secrets committed to the repository are strictly prohibited.

## Development Workflow & Git Discipline

- **SDD Framework**: GitHub Spec Kit (`.specify/` and `specs/`).
- **Approval Gates**: In Iterations 1 and 3, implementation code MUST NOT be written or committed before the instructor approves the specification (`KT-1`, `KT-4`).
- **Change Requests**: Iterations 2 and 3 MUST begin with a `CR:` commit updating `spec.md`, followed by synchronized updates to `plan.md` and `tasks.md` before modifying code or tests.
- **Commit Granularity**: Specification and plan commits MUST precede code commits in every iteration. A commit MUST be made before each new agent task and one commit per completed task, prefixed with the task identifier and requirement IDs (e.g., `T-07 [FR-04, FR-05] ...`). Uploading the project in a single giant commit is prohibited.
- **Documentation & Agent Rules**: Runtime rules for AI agents MUST live in `AGENTS.md`. Project setup instructions, AI assistant details, explicit assumptions, and the live traceability matrix MUST be maintained in `README.md` from Iteration 1 onward.

## Governance

This constitution supersedes all ad-hoc development practices. Amendments require an explicit update to `.specify/memory/constitution.md` with an incremented semantic version (`MAJOR.MINOR.PATCH`), updated `Last Amended` date, and rationale. Compliance with this constitution MUST be verified at every planning step (`Constitution Check` in `plan.md`), before task completion, and via `/speckit-analyze` before milestone submission.

**Version**: 1.0.0 | **Ratified**: 2026-12-10 | **Last Amended**: 2026-12-10
