# Project Rules for AI Agent

## Project Overview
Educational web application (Variant `N = 5`, Iteration 3 domain `5 mod 12 = 5`) developed using Spec-Driven Development (SDD) with GitHub Spec Kit.

## Startup Checklist (EVERY NEW THREAD)
- Read `.specify/memory/constitution.md` before planning, writing specs, or making changes.
- Verify current stage/gate (`KT-1`–`KT-6`) and check `git status` / `.specify/feature.json` before acting.
- Ask the user before creating unrequested extra files or posting external actions (e.g., GitHub Issues, commits, pushes) unless explicitly instructed.
- Always show proposed changes to the user first and wait for explicit approval before committing or proceeding to the next step.

## Language Rules (MANDATORY)
- **ALWAYS communicate with the user in Russian** in every response and every new thread/session, even when reading English files or skills.
- Write all SDD and repository documentation files (`constitution.md`, `spec.md`, `plan.md`, `tasks.md`, `AGENTS.md`, `README.md`) in **English**.
- Write all Git commit messages in **Russian** using task or change-request prefixes (`CR: ...`, `T-XX [FR-YY] ...`).

## Core Constitution Rules (Summary of `.specify/memory/constitution.md` v1.0.0)
- **Spec as Source of Truth**: Define behavior in `spec.md` BEFORE code, using prioritized user stories (`P1`/`P2`/`P3`), EARS requirements (`FR-xx`), testable acceptance criteria (`AC-xx.y`), undesirable-behavior cases (`If ..., then ...`), `Out of Scope`, and `Assumptions`. Keep `spec.md` strictly free of technology choices (no libraries, SQL schemas, HTTP routes, template engines, or HTML tags).
- **Human-in-the-Loop & Clarifications**: Never invent missing customer requirements. Run `speckit-clarify` for ambiguities; file unanswered customer questions as GitHub Issues with the `question` label (at least 2 meaningful questions per iteration). Record self-made decisions as explicit `Assumptions` in `spec.md` and `README.md`.
- **Traceability & Testing**: Maintain `FR-xx` → `T-yy` → Git commit → `pytest` (`test_ac_xx_y_...`) → traceability matrix in `README.md`. Every acceptance criterion (including undesirable behavior) needs a passing test using Flask's test client and a temporary DB copy (never the working `database.db`). Never delete previous iterations' tests; update them when requirements change.
- **Task Isolation & Verification**: Decompose work into thin vertical slices (`tasks.md`), one task per focused session. Never report a task complete without running `pytest` and showing its actual output.
- **Gates & Git Discipline**: Do NOT write or commit implementation code before instructor approval at `KT-1` (Iteration 1) and `KT-4` (Iteration 3). Spec and plan commits MUST precede code commits. Iterations 2 and 3 MUST start with a `CR:` commit updating `spec.md`, followed by synchronized `plan.md` and `tasks.md`. Make a commit before each task and one commit per completed task (`T-XX [FR-YY] ...`); never upload the project in one giant commit. Check compliance at `plan.md` (`Constitution Check`) and via `/speckit-analyze` before milestones.

## Stack & Hard Constraints
- Python 3.12+, Flask; entry point `main.py` at repo root; served at `http://localhost:5000`.
- HTML templates in `templates/`, CSS in `static/`.
- Iteration 1: plain HTML (no Jinja2 inheritance). Iteration 2+: Jinja2 with a shared base template.
- Iteration 3+: SQLite in `database.db` next to `main.py`; tables created by SQL; queries via `sqlite3` `cur.execute()` only (no ORM); form values passed strictly as query parameters.
- Forbidden: frontend JS frameworks (React, Vue, etc.), paid external services, passwords/API keys/secrets in the repository.

## Commands
- Run server: `python main.py`
- Run tests: `pytest`

## File Safety Rules
- Constitution & full governance: `.specify/memory/constitution.md`
- Feature artifacts: `specs/<feature>/spec.md`, `specs/<feature>/plan.md`, `specs/<feature>/tasks.md`
- Keep `SDD_методичка.pdf` and `ДЗ_веб-сайт_SDD_задание.pdf` local only; never stage, commit, or push them to GitHub unless explicitly instructed by the user.
- Do not modify files outside the project directory.
