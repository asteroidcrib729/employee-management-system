# Security Policy

## Supported Versions

| Version | Supported | Notes |
| --- | --- | --- |
| `1.0.x` (`main`) | Yes | Active Python `3.14` / SQLAlchemy ORM implementation |
| Historical coursework (`development-plans/legacy/`) | No | Preserved read-only for attribution and provenance; do not deploy or execute archived SQL |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue, pull request, or discussion containing exploit details, credentials, connection strings, tokens, or real employee data.

Use GitHub **Private Vulnerability Reporting** (enabled on this repository):

1. Open the repository **Security** tab and choose **Report a vulnerability**, or go directly to [New Security Advisory](https://github.com/asteroidcrib729/employee-management-system/security/advisories/new).
2. Include a clear description, affected component or file path, reproduction steps using synthetic data, and potential impact.
3. I will aim to acknowledge reports within 5 business days and share remediation status once triaged.

If you believe an Azure credential, `.env.*` file, or private database record has been exposed, treat it as an incident requiring immediate credential rotation and access isolation.

## Security Controls & Design

- **Authentication & passwords:** Random 16-byte salt with PBKDF2-HMAC-SHA256 at 600,000 iterations (`src/ems/security.py`). Verified legacy 64-character SHA-256 digests are accepted only to upgrade accounts transparently inside the login transaction. Interactive hidden password entry fails closed rather than echoing.
- **Database access & transport:** Parameterized SQLAlchemy ORM queries with `NullPool` and disabled `pyodbc` pooling (`src/ems/db.py`). Runtime Azure SQL connection files require TLS encryption and certificate validation (`Encrypt=yes;TrustServerCertificate=no;`).
- **Least privilege:** Separate database-contained runtime users (`ems_app_runtime`) hold only required DML/SELECT grants and have explicit `DENY` permissions on the supplemental journal and feature tables (`src/ems/sql/004_change_journal.sql`).
- **Automated checks:** Continuous linting, branch coverage, secret scanning (Gitleaks + GitHub secret scanning & push protection), locked dependency auditing (`pip-audit`), Dependabot alerts & security updates, PR dependency review, CodeQL (`security-extended`), and static code scanning run in GitHub Actions.

See [live database security verification](development-plans/DATABASE_SECURITY_VERIFICATION.md) and [free-only security hardening](development-plans/FREE_SECURITY_HARDENING.md) for verified evidence and operational guidance.

## Scope & Known Limitations

The following reflect documented architectural boundaries and are not unintended regressions unless behavior deviates from the docs:

- **Trusted-operator model:** Console `admin`/`viewer` roles govern the console service only. Anyone with direct access to a shared runtime SQL credential or local workstation files can bypass console RBAC.
- **No persistent lockout:** Five failed login attempts exit the current console process; there is no database-backed lockout or rate limiter.
- **Deferred paid services:** Native Azure SQL Auditing to an external protected destination and Microsoft Defender for SQL remain deferred under the free-only operating boundary.
- **Supplemental change journal:** Committed DML/DDL triggers cannot resist database-owner compromise and exclude `SELECT` reads and rolled-back statements.
- **Archived coursework:** Known weaknesses in `development-plans/legacy/original-source.zip` (including unsalted SHA-256 and an unguarded drop script) are preserved solely as historical artifacts and are not part of the active application.
- **Private data & environments:** Real `.env.*` files, Azure tokens, and `.local/` outputs are excluded from Git and packaging. Never use preview or CI environments for real employee data.
