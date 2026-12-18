# Contributing

Thank you for contributing to the Employee Management System.

## Development Setup

```powershell
uv python install 3.14.7
uv --cache-dir .venv/.uv-cache sync --locked
```

Keep credentials, `.env.preview`, `.env.production`, tokens, and `.local/` outputs private. Never commit secrets or real employee data.

## Testing Strategy

This project intentionally uses Python's standard-library **`unittest`** framework rather than `pytest`:

- Zero additional test-runner dependencies or transitive supply-chain surface.
- `scripts/test_azure_migrations.py` directly subclasses `tests.test_sql_server.SqlServerTests`.
- Isolated SQLite fixtures already achieve >90% branch coverage (minimum gate: **85%**).

## Verification Checklist

Run from the repository root before opening a pull request:

```powershell
uv --cache-dir .venv/.uv-cache run --locked python -m unittest discover -s tests -v
uv --cache-dir .venv/.uv-cache run --locked coverage run -m unittest discover -s tests
uv --cache-dir .venv/.uv-cache run --locked coverage report
uv --cache-dir .venv/.uv-cache run --locked ruff check .
uv --cache-dir .venv/.uv-cache run --locked ruff format --check .
uv --cache-dir .venv/.uv-cache run --locked python scripts/validate_repository.py
npx --yes markdownlint-cli2 "**/*.md"
```

If you have VS Code with `meta.pyrefly` installed, verify **0 errors** in the Problems panel (configured via `[tool.pyrefly]` in `pyproject.toml`).

## Security

Do **not** open public issues for security vulnerabilities. Follow [SECURITY.md](SECURITY.md) to report privately via GitHub Security Advisories.
