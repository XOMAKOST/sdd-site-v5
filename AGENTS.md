# Project Rules for AI Agent

## Project Overview
Educational web application (Variant 5) developed using Spec-Driven Development (SDD) with GitHub Spec Kit.

## Language Rules (MANDATORY)
- **ALWAYS communicate with the user in Russian** in every response and every new thread/session, even when reading English files or skills.
- Write all SDD and repository documentation files (`constitution.md`, `spec.md`, `plan.md`, `tasks.md`, `AGENTS.md`, `README.md`) in **English**.
- Write all Git commit messages in **Russian** using task or change-request prefixes (`CR: ...`, `T-XX [FR-YY] ...`).

## Stack & Hard Constraints
- Python 3.12+, Flask; entry point `main.py` at repo root; served at `http://localhost:5000`.
- HTML templates in `templates/`, CSS in `static/`.
- Iteration 1: plain HTML (no Jinja2 inheritance). Iteration 2+: Jinja2 with a shared base template.
- Iteration 3+: SQLite in `database.db` next to `main.py`; tables created by SQL; queries via `sqlite3` `cur.execute()` only (no ORM); form values passed strictly as query parameters.
- Forbidden: frontend JS frameworks (React, Vue, etc.), paid external services, passwords/API keys/secrets in the repository.

## Commands
- Run server: `python main.py`
- Run tests: `pytest`

## Workflow Rules
- Constitution & full governance: `.specify/memory/constitution.md`
- Feature artifacts: `specs/<feature>/spec.md`, `specs/<feature>/plan.md`, `specs/<feature>/tasks.md`
- One task — one focused session. Do not write code before `spec.md`, `plan.md`, and `tasks.md` are approved (and instructor-approved at KT-1 / KT-4).
- Never report a task complete without running `pytest` and showing its actual output.
- Keep `SDD_методичка.pdf` and `ДЗ_веб-сайт_SDD_задание.pdf` local only; never stage, commit, or push them to GitHub unless explicitly instructed by the user.
- Do not modify files outside the project directory.
