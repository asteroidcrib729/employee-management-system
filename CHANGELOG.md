# Changelog

All notable changes to this project are documented here based on repository history.

## Unreleased

- Renamed `development-plans/` to `docs/` and updated all references, validation scripts, packaging rules, and SQL Server integration tests.
- Moved local `.ruff_cache`, `.uv-cache`, `dist`, and `.coverage` into `.venv/` and configured Ruff and coverage paths in `pyproject.toml`.
- Added `.vscode/` IDE configuration (`settings.json`, `extensions.json`, `launch.json`, `tasks.json`), `.gitattributes`, `.editorconfig`, `.markdownlint-cli2.jsonc`, `CONTRIBUTING.md`, `CHANGELOG.md`, and GitHub issue/PR templates.
- Configured Pyrefly (`[tool.pyrefly]`, `preset = "default"`) and fixed all type-checking and markdownlint findings across the codebase.

## 1.0.0

- Embedded Mermaid ERD, DFD, and Use Case diagrams and a sample CLI session preview in `README.md`; trimmed Azure SQL runbook prose into `docs/`.
- Added `SECURITY.md` and dedicated GitHub Actions workflows for Dependency Security, Secret Scanning, CodeQL, Code Scanning (Ruff `S` SARIF), and Security Review while keeping `security.yml` as the baseline gate.
- Enabled GitHub Dependabot alerts, Dependabot security updates, and private vulnerability reporting.
- Upgraded Python dependencies (`pyodbc 5.5.0`, `SQLAlchemy 2.1.10`, `coverage 7.18.0`, `ruff 0.17.8`, `PyYAML 6.0.5`, and transitive `filelock 4.6.2` resolving 30 CVEs) and GitHub Actions pins (`setup-uv v10.4.2`, `codeql-action v4`, `uv 0.14.0`).
- Updated `requires-python` to `>=3.14.7,<3.15` for Dependabot Python 3.14.x compatibility and fixed PEP 440 canonical ordering checks in `scripts/validate_package.py`.
- Modernized the original coursework console application into a `src/ems/` package with SQLAlchemy ORM, PBKDF2-HMAC-SHA256 authentication, RBAC (`admin`/`viewer`), versioned SQL migrations, committed-change journal (`004_change_journal.sql`), LocalDB CI integration, Apache-2.0 licensing, and preserved legacy artifacts under `docs/legacy/`.
