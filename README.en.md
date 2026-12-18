<div align="center">

# Tounvou

**Management platform for a multi-campus German language school**
Enrolment · Teaching · Finance · Reporting, in French and German

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

<img src="docs/screenshots/tableau-de-bord.png" alt="Dashboard" width="900">

[Français](README.md) · **English** · [Deutsch](README.de.md)

</div>

> Public documentation repository. The Tounvou source code is private.

> The application interface is available in French and German. The in-depth
> documentation (architecture, contribution guide, changelog) is written in French.

## Contents

- [The problem](#the-problem)
- [Features](#features)
- [Roles and permissions](#roles-and-permissions)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Quality and tests](#quality-and-tests)
- [Production](#production)
- [Security](#security)
- [Code layout](#code-layout)
- [Documentation](#documentation)
- [License](#license)

## The problem

A German language centre in Cameroon takes in new learners every month, from
level A1 to C1. Each level lasts two months: classes five days a week, an
assessment every Saturday, a progression exam, and the TELC exam from B1 onwards.
Tuition is paid in at most four instalments within 30 days. Several campuses,
each with its own coordinator and secretariat, are supervised by management
(Admin, Managing Director, General Coordination).

Tounvou replaces paper registers and spreadsheets with a single application in
which everyone sees **only their own** campuses and can do **only what their
permissions allow**.

## Features

| Area | What the application does |
|---|---|
| **Enrolment** | Monthly intakes, classes and cohorts per level, learner records (duplicate detection, suspension with a reason), Excel/CSV import validated before writing, Excel export |
| **Teaching** | Generated timetable (classes, tutorials, Saturday assessments) with conflict detection, attendance validated per session, module-weighted grades, level progression from configurable rules, TELC sessions |
| **Teachers** | Directory, availability, workload, evaluations; staff attendance recorded by the campus secretariat |
| **Finance** | Automatic invoicing (registration fee for new learners only, tuition in 1 to 4 instalments), multi-method cash desk (cash, Orange Money, MTN MoMo, bank transfer), receipts, **clearance per instalment**, arrears and reminders, audited cancellations, learning kits |
| **Reporting** | Dashboard, **financial overview** (invoiced / collected / outstanding by level, class and campus; arrears ageing; accounting Excel export), campus cards (fill rate, team, attendance, amounts due) |
| **Documents** | Completion and participation certificates, numbered and reprintable identically |
| **Learner / parent portal** | Account opened by the secretariat: payment schedule and clearances, published grades, attendance, upcoming sessions, certificates |
| **Administration** | Accounts, **editable groups and permissions** (bounded delegation), fee scales, rooms, settings, searchable and exportable activity log, notification centre, backup monitoring |

## Roles and permissions

29 fine-grained permissions, bundled into groups the administrator can edit;
any group can be given any permission. Built-in roles:

| Role | Scope | Typical permissions |
|---|---|---|
| Administrator | all campuses | everything, including groups, settings and backups |
| Managing Director (DG) | all campuses | supervision, finance, activity log, campus and campus-account management |
| General Coordination (CG) | all campuses | supervision, classes, timetables, teacher evaluation |
| Campus coordination | own campus | enrolment, teaching, attendance, finance (read-only) |
| Secretariat | own campus | registrations, cash desk and clearances, staff attendance, import |
| Teacher / tutor | own classes | attendance, grades, progression proposals |
| Learner / parent | own record | read-only learner portal |

The server is the single source of authority: the interface hides what is not
allowed, the API refuses it and logs the attempt.

## Screenshots

| Learner record | Financial overview |
|---|---|
| <img src="docs/screenshots/dossier-apprenant.png" alt="Learner record" width="440"> | <img src="docs/screenshots/tableau-financier.png" alt="Financial overview" width="440"> |

| Campus cards | Dashboard |
|---|---|
| <img src="docs/screenshots/campus.png" alt="Campus cards" width="440"> | <img src="docs/screenshots/tableau-de-bord.png" alt="Dashboard" width="440"> |

<sub>Screenshots taken on generated demo data (fictitious names), French interface.</sub>

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>React + TypeScript"] -->|HTTPS| P["TLS reverse proxy"]
    P --> N["nginx<br/>static files, CSP"]
    N -->|/api/| A["Go API<br/>net/http"]
    A --> D[("MySQL 8.4")]
    B["scripts/backup.sh<br/>cron"] -->|dump + tracking| D
```

- **Modular monolith**: a Go API (standard library, no framework) and a React
  SPA, deployed as two containers behind nginx.
- **Pure business rules** (`internal/domain`): payment schedules, grades,
  progression, timetable conflicts… tested without a database (94–100% coverage).
- **Campus isolation** enforced in every SQL query from the user's permissions,
  re-read from the database on every request.
- **Versioned SQL migrations**, embedded in the binary and applied at startup.

Details and design decisions (in French): [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quality and tests

```bash
bash scripts/test.sh                  # → "TOUS LES TESTS PASSENT" (all tests pass)
```

| Level | Content |
|---|---|
| Go unit tests | 112 test functions; business rules at 94–100% coverage |
| Integration | 18 suites against a real MySQL: permissions, campus isolation, finance, audit log… |
| Interface | 102 Vitest + Testing Library tests, strict TypeScript |
| CI | GitHub Actions on every push and pull request: gofmt, go vet, tests with `-race`, MySQL integration, interface tests and build, Docker image builds |

## Production

```bash
cp .env.example .env                  # fill in every value
openssl rand -base64 48               # for JWT_SECRET and the MySQL passwords
docker compose -f docker-compose.prod.yml --env-file .env up -d --build
```

- With `APP_ENV=production`, the API **refuses to start** if a secret is
  missing, too short or still set to a development value.
- Only the interface is published (`127.0.0.1:8000` by default). The database
  and the API are not exposed: nginx forwards `/api/`. Put an HTTPS reverse
  proxy (Caddy, Traefik, nginx) in front; never expose plain HTTP.
- Upgrading: `git pull`, then the same command; migrations apply automatically.
  Take a backup first.
- `ADMIN_PASSWORD` is only read when the account is created: change the
  password afterwards from "My profile" and clear the variable.

### Backups

```bash
scripts/backup.sh -f docker-compose.prod.yml
```

Consistent dump (`--single-transaction`), compressed and **verified** before
being kept, with rotation (`BACKUP_KEEP_DAYS`). Every run, successful or not,
is recorded: the application alerts the administrator when the last backup
failed or is older than 26 hours (Administration › Backups).

```cron
0 2 * * * cd /srv/tounvou && scripts/backup.sh -f docker-compose.prod.yml >> backups/backup.log 2>&1
```

Restore (a safety backup is taken first):

```bash
scripts/restore.sh backups/tounvou-YYYYMMDD-HHMMSS.sql.gz --yes -f docker-compose.prod.yml
docker compose -f docker-compose.prod.yml restart api
```

Regularly test a restore into another database
(`scripts/restore.sh FILE --yes --db tounvou_verif`) and copy backups off the server.

## Security

- Hashed passwords (bcrypt); signed 12-hour sessions (HS256); permissions and
  account status re-read on every request, so a revocation applies immediately.
- Brute-force protection: 15-minute lockout after 5 failures per login or 30 per address.
- Campus isolation; a delegate can only grant permissions they hold themselves.
- Activity log of every write, sign-in, export and denied access (never request
  bodies or passwords).
- nginx: strict CSP (no external or inline scripts), anti-framing, `nosniff`.

Report a vulnerability: [SECURITY.md](SECURITY.md).

## Code layout

```
backend/
  cmd/api            entry point: configuration, migrations, HTTP server
  cmd/demo           demo data generator
  internal/domain    pure business rules (no I/O), unit-tested
  internal/store     MySQL access (queries, transactions)
  internal/api       routes, permission checks, audit log; integration tests z*_integration_test.go
  internal/auth      tokens, permissions, groups
  migrations         versioned SQL schema (001 → 014)
frontend/src
  pages/             one screen per module
  nav.tsx            menu and permission required per entry
  i18n.tsx           French / German strings
docs/                architecture, requirements, mock-ups, import templates
scripts/             tests, backup, restore
```

## Documentation

| Document | Content |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture, security model, design decisions (FR) |
| [docs/cahier-des-charges.txt](docs/cahier-des-charges.txt) | Requirements as stated by the school (FR) |
| [CHANGELOG.md](CHANGELOG.md) | Release history (FR) |

## License

This documentation (text and screenshots) is released under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
license ([full text](LICENSE)). You may share and adapt it, including for
commercial purposes, provided you credit "Tounvou" and this repository and
indicate any changes made.

The Tounvou software itself is not covered by this license: its source code is private.
