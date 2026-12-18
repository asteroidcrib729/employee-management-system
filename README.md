# Employee Management System

[![Quality and tests](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/ci.yml)
[![Security](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/security.yml)
[![Dependency Security](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/dependency-security.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/dependency-security.yml)
[![Secret Scanning](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/secret-scanning.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/secret-scanning.yml)
[![CodeQL](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/codeql.yml)
[![Code Scanning](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/code-scanning.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/code-scanning.yml)
[![Security Review](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/security-review.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/employee-management-system/actions/workflows/security-review.yml)

A Python and SQL Server / Azure SQL console application for employee administration, built with SQLAlchemy ORM, strict input validation, role-based access control, versioned SQL migrations, and automated CI/security pipelines.

Preserved original coursework reports, diagrams, archive, and source live under [development-plans/legacy](development-plans/legacy/README.md). Current architecture details live in [design.md](development-plans/design.md).

> **Scope note:** This is a trusted-operator console administration tool. It does **not** implement payroll processing, attendance tracking, payroll history, employee self-service, dashboards, or analytics.

## Architecture & Diagrams

### Entity-Relationship Diagram (ERD)

The active version-1 schema (`src/ems/sql/001_schema.sql` and `src/ems/models.py`) enforces a composite foreign key from `Employees(PositionID, DepartmentID)` to `Positions(PositionID, DepartmentID)` so an employee cannot be assigned to a position outside their department. The optional hardening extension (`src/ems/sql/004_change_journal.sql`) adds `EMS_ChangeJournal` and `EMS_SecurityFeatures` with runtime `DENY` protections.

```mermaid
erDiagram
    Departments ||--o{ Positions : contains
    Departments ||--o{ Employees : employs
    Positions ||--o{ Employees : assigns
    Employees ||--o{ PerformanceReview : receives

    Departments {
        varchar DepartmentID PK "VARCHAR(10), DEPT000001"
        varchar DepartmentName "VARCHAR(100)"
        varchar DepartmentLocation "VARCHAR(100)"
        date CreationDate
    }
    Positions {
        varchar PositionID PK "VARCHAR(10), POST000001"
        varchar PositionTitle "VARCHAR(100)"
        varchar DepartmentID FK "VARCHAR(10), unique with PositionID"
        decimal MinSalary "DECIMAL(12,2)"
        decimal MaxSalary "DECIMAL(12,2)"
        varchar JobDescription "VARCHAR(100), nullable"
    }
    Employees {
        varchar EmployeeID PK "VARCHAR(9), EMP000001"
        varchar FirstName "VARCHAR(50)"
        varchar LastName "VARCHAR(50)"
        varchar Email "VARCHAR(100), nullable"
        varchar PhoneNumber "VARCHAR(16), nullable"
        date HireDate
        decimal BaseSalary "DECIMAL(12,2), monthly recurring"
        decimal Bonus "DECIMAL(12,2), monthly recurring"
        decimal AnnualCompensation "computed (BaseSalary+Bonus)*12"
        date PayDate
        varchar DepartmentID FK "VARCHAR(10)"
        varchar PositionID FK "VARCHAR(10)"
    }
    PerformanceReview {
        varchar ReviewID PK "VARCHAR(9), REV000001"
        varchar EmployeeID FK "VARCHAR(9)"
        date ReviewDate
        varchar Comments "VARCHAR(255), nullable"
        int Rating "0 to 9"
    }
    Sign_Up {
        varchar Username PK "VARCHAR(20)"
        varchar Password "VARCHAR(255), PBKDF2-HMAC-SHA256"
        varchar Role "admin or viewer"
    }
    EMS_SchemaVersion {
        int Version PK "1"
    }
    EMS_ChangeJournal {
        bigint EventId PK "optional extension"
        datetime2 OccurredUtc
        uniqueidentifier StatementId
        nvarchar DatabaseActor "NVARCHAR(128)"
        varchar ObjectName "VARCHAR(128)"
        varchar Operation "VARCHAR(40)"
        nvarchar EntityId "NVARCHAR(128), nullable"
        varchar SubjectRole "VARCHAR(10), nullable"
    }
    EMS_SecurityFeatures {
        varchar Feature PK "VARCHAR(40), optional extension"
        int Version
        datetime2 InstalledUtc
    }
```

### Data Flow Diagram (DFD)

```mermaid
flowchart LR
    Operator["Database Operator"]
    Admin["Administrator"]
    Viewer["Viewer"]

    CLI["Console UI (src/ems/cli.py)"]
    Auth["Validation & Security (validation.py, security.py)"]
    Service["RBAC Service Layer (service.py)"]
    ORM["SQLAlchemy ORM (models.py, NullPool)"]
    SQLScripts["Allowlisted Admin SQL (src/ems/sql/*.sql)"]
    DB[("SQL Server / Azure SQL (dbo schema + constraints)")]
    Triggers["DML & DDL Triggers (004_change_journal.sql)"]
    Journal[("EMS_ChangeJournal (owner-only metadata)")]

    Operator -->|"--init-db / --migrate / --seed-demo / --create-admin"| CLI
    Admin -->|"CRUD, reports, account creation"| CLI
    Viewer -->|"List departments & position descriptions"| CLI

    CLI -->|"Hidden password & prompts"| Auth
    Auth -->|"Validated inputs & PBKDF2 verify"| Service
    Service -->|"Authorized ORM queries & locks"| ORM
    CLI -->|"Operator DDL commands"| SQLScripts
    ORM -->|"TLS + bound params (short sessions)"| DB
    SQLScripts -->|"Transactional XACT_ABORT"| DB
    DB -->|"AFTER INSERT/UPDATE/DELETE & DDL"| Triggers
    Triggers -->|"No secrets or SQL text"| Journal
```

### Use Case Diagram

```mermaid
flowchart LR
    subgraph Actors
        Op(["Database Operator"])
        Adm(["Administrator"])
        Vwr(["Viewer"])
    end

    subgraph System["Employee Management System"]
        UC1(("Initialize / Migrate Schema"))
        UC2(("Seed Fictional Demo Data"))
        UC3(("Bootstrap First Admin"))
        UC4(("Log In / Out"))
        UC5(("List Departments & Positions"))
        UC6(("Manage Departments & Positions"))
        UC7(("CRUD Employees & Reviews"))
        UC8(("View Combined Employee Report"))
        UC9(("Create Admin / Viewer Accounts"))
    end

    Op --> UC1
    Op --> UC2
    Op --> UC3
    Adm --> UC4
    Adm --> UC5
    Adm --> UC6
    Adm --> UC7
    Adm --> UC8
    Adm --> UC9
    Vwr --> UC4
    Vwr --> UC5
```

> Historical coursework diagrams (DFD, ERD, UCD) and reports remain archived unchanged under [development-plans/legacy](development-plans/legacy/README.md).

## Sample CLI Session Preview

Formatted output generated from the actual prompts in `src/ems/cli.py`, queries in `src/ems/service.py`, and fictional sample records in `src/ems/sql/003_seed_demo.sql`:

```text
$ uv run ems

Employee Management System
0. Exit
1. Log in
Choice: 1
Username: admin
Password:
Logged in as admin (admin).

0. Exit
1. Log out
2. List departments
3. List positions
4. Add department
5. Add position
6. Add employee
7. List employees
8. Update employee
9. Remove employee
10. Add review
11. List reviews
12. Employee report
13. Create account
Choice: 12
EmployeeID: EMP000001
FirstName: John
LastName: Doe
DepartmentName: HR
PositionTitle: HR Manager
BaseSalary: 50000.00
Bonus: 5000.00
AnnualCompensation: 660000.00
ReviewID: REV000001
ReviewDate: 2026-11-01
Comments: Excellent performance.
Rating: 9

Choice: 1

Employee Management System
0. Exit
1. Log in
Choice: 1
Username: viewer1
Password:
Logged in as viewer1 (viewer).

0. Exit
1. Log out
2. List departments
3. List positions
Choice: 12
Invalid choice or administrator access required.
```

## Key Capabilities & Rules

- **RBAC:** `admin` manages departments, positions, employees, reviews, combined left-joined reports, and accounts; `viewer` reads departments and position descriptions only (salary ranges, employees, reviews, and reports are blocked).
- **Passwords:** No public signup. First administrator is bootstrapped by a database operator (`--create-admin`). Passwords use hidden terminal input (no echo fallback) and salted PBKDF2-HMAC-SHA256 at 600,000 iterations. Verified legacy SHA-256 hashes upgrade inside the login transaction. Five failed logins close the session.
- **Validation & Transactions:** `BaseSalary` and `Bonus` are **monthly recurring amounts** (`AnnualCompensation = (BaseSalary + Bonus) * 12`), bounded `0`–`9,999,999,999.99` with up to 2 decimal places. Phone numbers preserve optional `+` and 7–15 digits. Ratings are `0–9`. Reads/writes use SQLAlchemy ORM bound parameters, `NullPool`, disabled `pyodbc` pooling, `SET XACT_ABORT ON`, and SQL Server `UPDLOCK, HOLDLOCK` hints for bootstrap and competing edits.
- **Database Permissions:** Runtime accounts (`ems_app_runtime`) receive only `SELECT`/`INSERT`/`UPDATE`/`DELETE` on the five app tables plus `SELECT` on `EMS_SchemaVersion` and `EmployeeManagementView`, with explicit `DENY` on `EMS_ChangeJournal` and `EMS_SecurityFeatures`.

## Quickstart

### Requirements

- Python `>=3.14.7,<3.15` (`.python-version` pins `3.14.7`) and [uv](https://docs.astral.sh/uv/)
- SQL Server 2016 SP1+ or Azure SQL Database
- [Microsoft ODBC Driver 18 for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)

### Install & Launch

```powershell
uv python install 3.14.7
uv sync --locked

# Copy .env.example to .env.preview / .env.production and configure runtime credentials
uv run ems            # Preview (default)
uv run ems production # Production
```

`--env-file <path>` selects a custom operator configuration (cannot be combined with an environment name). Existing process `EMS_CONNECTION_STRING` overrides take precedence without being mutated. Missing files fail closed. Initial connection opening retries Azure serverless resume error `40613` up to three times (5, 10, 15s); application writes are never automatically retried.

### New Database Setup

```powershell
uv run ems --env-file .env.preview.admin --init-db
uv run ems --env-file .env.preview.admin --create-admin
uv run ems --env-file .env.preview.admin --seed-demo   # optional: inserts missing fictional IDs only
```

For full free-tier Azure SQL provisioning, firewall rules, contained users, cost-budget controls, and live workstation environment notes, see:
- [Azure SQL Setup Guide (production & preview)](development-plans/AZURE_SQL_SETUP_GUIDE.md)
- [Current Azure Environment Notes](development-plans/AZURE_ENVIRONMENT.md)

## Existing coursework database

Back up and verify the database, stop active sessions, run [000_preflight_legacy.sql](src/ems/sql/000_preflight_legacy.sql) (read-only), reconcile any inconsistencies explicitly (e.g., original sample `EMP000005`), then migrate transactionally:

```powershell
uv run ems --env-file .env.migration.admin --migrate
uv run ems --env-file .env.migration.admin --create-admin
```

Existing records, reviews, usernames, and password hashes are preserved; legacy accounts become `viewer`. Phones become `VARCHAR(16)` and money becomes `DECIMAL(12,2)`. See [design.md](development-plans/design.md) for schema details.

## Verification & CI

```powershell
uv run python -m unittest discover -s tests -v
uv run coverage run -m unittest discover -s tests -v
uv run coverage report
uv run ruff check .
uv run ruff format --check .
uv run python scripts/validate_repository.py
```

Unit tests run against isolated SQLite fixtures (`NullPool` + real SQLAlchemy sessions) with an 85% branch-coverage gate; hosted CI also runs both SQL Server integration contracts against disposable Windows LocalDB. Opt-in cloud acceptance tests and live security checks are documented in:
- [CI and Testing Guide](development-plans/CI_AND_TESTING.md)
- [Verification Record](development-plans/verification.md)
- [Database Security Verification](development-plans/DATABASE_SECURITY_VERIFICATION.md)
- [Free-Only Security Hardening](development-plans/FREE_SECURITY_HARDENING.md)
- [Security Policy](SECURITY.md)

Runtime dependencies: `SQLAlchemy 2.1.10`, `pyodbc 5.5.0`. Development checks: `Ruff 0.17.8`, `coverage 7.18.0`, `pip-audit 2.10.1`, `PyYAML 6.0.5`, `setuptools 84.2.1` (exact hashes in `uv.lock`).

## Layout

```text
src/ems/                    Console CLI, ORM models, validation, auth, and RBAC service
src/ems/sql/                Preflight, schema, legacy migration, seed, and change journal
scripts/                    Repository/package validation, secret scanning, and Azure operator tools
tests/                      Unit, ORM, console, security review, and opt-in SQL Server/Azure tests
.github/workflows/          CI, Security, Dependency Security, Secret Scanning, CodeQL, Code Scanning, Security Review
development-plans/          Design notes, Azure SQL guides, verification, and security records
development-plans/legacy/   Preserved coursework artifacts and SHA-256 digests
```

## License

Released under the [Apache License 2.0](LICENSE) with attribution in [NOTICE](NOTICE). See [licensing and attribution](development-plans/LICENSING.md) for details.
