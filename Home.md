<div align="center">

# FaizApp

### Field Operations Automation Platform

Internal platform for automating field-team workflows, photo-report accounting, verification, statistics, and operational control.

**Status:** Active Development · Early Pilot / MVP

</div>

---

## About FaizApp

**FaizApp** is an internal field-operations platform being developed to reduce repetitive manual work involved in managing sales representatives and merchandising teams.

The system currently uses **Telegram as its primary interface** and is being built as a modular Go application backed by PostgreSQL.

The long-term goal is not simply to count photos. FaizApp is intended to provide a structured operational system for:

- field employee registration and identification;
- photo-report processing;
- merchandising accounting;
- dispatcher verification;
- corrections and comments;
- plan tracking;
- operational statistics;
- automated notifications;
- management reporting.

The primary business unit is **completed and accepted merchandising work**, while photos serve as evidence used to record and verify that work.

---

## Current Development Status

FaizApp is in the **photo-intake stage**. Registration, roles, assignments and the first photo pipeline are implemented and used in manual tests.

### Implemented

- [x] Go project foundation, typed and validated configuration
- [x] Telegram Bot API, long polling
- [x] PostgreSQL pool, migrations applied at startup
- [x] Registration with own contact, administrator approval or rejection
- [x] Roles, work groups, territories, SR-code assignment
- [x] Photo intake: download, SHA-256, exact-duplicate rejection
- [x] Photos from unregistered senders + registration link
- [x] Photo counting only for sales representatives and supervisors
- [x] Parallel photo workers and configurable photo timeout
- [x] Local `make check`, pre-push hook, GitHub Actions CI, `govulncheck`
- [x] Integration tests against a separate test database

### In progress — reliable photo intake

- [x] Album id stored as `media_group_id` (metadata only, [#61](https://github.com/MahmudovMZ/faizapp/issues/61))
- [x] Durable photo queue with retries ([#62](https://github.com/MahmudovMZ/faizapp/issues/62))
- [x] Reply only on anomalies ([#63](https://github.com/MahmudovMZ/faizapp/issues/63))
- [x] Registration link sent exactly once, also when the first photo is a duplicate ([#64](https://github.com/MahmudovMZ/faizapp/issues/64))
- [ ] Photos sent as files and other media ([#65](https://github.com/MahmudovMZ/faizapp/issues/65))

### Done — reports

- [x] Merch = photos ÷ photos per merch of the brand, half-up rounding ([#15](https://github.com/MahmudovMZ/faizapp/issues/15))
- [x] Reports at 12:30 and 16:00 and month-to-date merch, sent by the bot itself ([#18](https://github.com/MahmudovMZ/faizapp/issues/18), see [[Reports]])

### Next

1. VPS deployment with backups ([#67](https://github.com/MahmudovMZ/faizapp/issues/67)) and acceptance validation ([#20](https://github.com/MahmudovMZ/faizapp/issues/20));
2. dispatcher verification ([#14](https://github.com/MahmudovMZ/faizapp/issues/14)) and corrections ([#16](https://github.com/MahmudovMZ/faizapp/issues/16));
3. reminders ([#17](https://github.com/MahmudovMZ/faizapp/issues/17)) and weekly/monthly reports on request ([#18](https://github.com/MahmudovMZ/faizapp/issues/18)).

See [[Status and Roadmap]] for details and [Milestones](https://github.com/MahmudovMZ/faizapp/milestones) for live progress.

---

## System Architecture

FaizApp follows a **modular monolith** architecture.

```text
                    Telegram
                        │
                        ▼
                Telegram Bot API
                        │
                        ▼
                 Long polling ──► photo_jobs ──► photo workers (PHOTO_WORKERS)
                        │
                        ▼
                Telegram transport
                        │
                        ▼
                    Services
                        │
                        ▼
                  Repositories
                        │
                        ▼
                   PostgreSQL
```

A report scheduler runs next to the bot: it sends the 12:30 and 16:00 reports and the month-to-date merch to dispatchers (see [[Reports]]). Reminders are planned.

The application is intentionally being developed incrementally.

Microservices, distributed infrastructure, AI processing, and other complex components are not introduced until actual requirements justify them.

---

## Core Business Flow

The planned high-level operational flow is:

```text
Employee
    │
    ▼
Telegram
    │
    ▼
FaizApp
    │
    ├── Registration
    │
    ├── Photo Reports
    │
    ├── Merch Accounting
    │
    ├── Dispatcher Verification
    │
    ├── Corrections
    │
    ├── Statistics
    │
    └── Notifications
    │
    ▼
Management Reporting
```

During the pilot stage, **visual verification remains a human responsibility**.

FaizApp automates the technical and accounting workflow around that verification.

---

## Documentation

### In this Wiki

- [[Status and Roadmap]] — what is done, what is next, known limitations
- [[Photo Intake]] — how photos are received, stored and counted
- [[Configuration]] — `.env` reference
- [[Local Development]] — running the bot, checks and tests

### In the repository

- [README](https://github.com/MahmudovMZ/faizapp/blob/develop/README.md)
- [Architecture overview](https://github.com/MahmudovMZ/faizapp/blob/develop/docs/architecture/overview.md)
- [Privacy policy](https://github.com/MahmudovMZ/faizapp/blob/develop/docs/privacy-policy.md)

> Pages are added when the corresponding part of the system becomes sufficiently defined. Empty speculative documentation should be avoided.

---

## Development Workflow

The project follows an incremental development workflow:

```text
Backlog
   ↓
Todo
   ↓
In Progress
   ↓
Review
   ↓
Done
```

Code delivery follows:

```text
Implementation
      ↓
Local Quality Gate
      ↓
Commit
      ↓
Push
      ↓
GitHub Actions
      ↓
Review
      ↓
Merge
```

Before pushing, local checks are executed with:

```bash
make check
```

The repository pre-push hook can automatically execute the same quality gate.

---

## Quality Gates

The current CI foundation checks:

| Check | Purpose |
|---|---|
| `gofmt` | Go source formatting |
| `git diff --check` | Whitespace errors |
| `go mod verify` | Module integrity |
| `.env` tracking check | Secret-file protection |
| `go vet ./...` | Static analysis |
| `go test -race -cover ./...` | Tests, race detection and coverage |
| `go build ./...` | Compilation |
| `govulncheck ./...` | Known Go vulnerabilities |

CI runs through **GitHub Actions**.

---

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Go 1.26 |
| Database | PostgreSQL |
| Telegram | Telegram Bot API |
| PostgreSQL Driver | pgx v5 (pool of 10 connections) |
| Migrations | golang-migrate, applied at startup |
| Configuration | Environment variables |
| CI | GitHub Actions |
| Version Control | Git / GitHub |
| Current Bot Transport | Long Polling |

---

## Security Principles

FaizApp follows several baseline security rules:

- secrets must never be committed to Git;
- `.env` remains local;
- `.env.example` contains placeholders only;
- credentials must not appear in logs;
- authorization must be enforced by the application;
- Telegram UI visibility is not considered authorization;
- persistent operational data belongs in PostgreSQL rather than process memory.

---

## Project Principles

### Build only what is currently needed

FaizApp is developed incrementally rather than designing the entire future system upfront.

### Keep business logic independent

Telegram is currently the interface, but core business rules should not become permanently coupled to Telegram-specific implementation details.

### Preserve operational history

Important business events should be stored in a form that allows statistics and historical analysis to be reconstructed.

### Automate deterministic work first

Counting, validation, duplicate detection, statistics, notifications, and other deterministic operations are automated before introducing AI-based decisions.

### Human verification remains authoritative during the pilot

The system assists the dispatcher rather than attempting to prematurely replace visual verification.

---

## Roadmap

The detailed roadmap with issue links is on [[Status and Roadmap]].

| Area | State |
|---|---|
| Foundation, configuration, CI | ✅ Done |
| PostgreSQL, migrations | ✅ Done |
| Registration, roles, assignments | ✅ Done |
| Photo intake (hash, duplicates, unregistered senders, counting by role, workers) | ✅ Done |
| Durable photo queue with retries | ✅ Done |
| Anomaly-only replies, registration link once | ✅ Done |
| Photos sent as files and other media | 🟡 Planned |
| Merch accounting, daily reports, month-to-date merch | ✅ Done |
| Dispatcher verification, corrections | ⬜ Planned |
| Plans, reminders, weekly/monthly reports on request | ⬜ Planned |
| VPS deployment, backups, monitoring | ⬜ Planned |
| Advanced analytics, AI-assisted photo analysis | ⬜ Future |

---

## Documentation Policy

The priority of information is:

1. current repository code and behavior;
2. latest approved project decisions;
3. current technical documentation;
4. historical planning documents;
5. assumptions.

Documentation must clearly distinguish between:

**Implemented** · **In Progress** · **Planned**

Planned functionality must never be presented as already implemented.

---

<sub>FaizApp is under active development. This Wiki reflects the current project architecture and approved development direction.</sub>
