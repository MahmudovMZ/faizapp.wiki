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

FaizApp is currently in the **foundation stage**.

### Completed

- [x] Go project foundation
- [x] Environment-based configuration
- [x] Typed configuration
- [x] Configuration validation
- [x] Telegram Bot API initialization
- [x] Long Polling
- [x] Basic Telegram update handling
- [x] Minimal `/start` flow
- [x] PostgreSQL configuration
- [x] Local pre-push quality checks
- [x] GitHub Actions CI
- [x] Architecture documentation foundation

### Current Milestone

**PostgreSQL Foundation**

The next technical stage includes:

- connection pool;
- application-owned database lifecycle;
- connection health check;
- graceful shutdown;
- migration foundation.

### Next

After the PostgreSQL foundation:

1. database schema and migrations;
2. user registration;
3. roles and TP assignment;
4. photo-report processing;
5. duplicate detection;
6. merch accounting;
7. dispatcher verification;
8. plans and statistics;
9. scheduled notifications and reporting.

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
                 ┌─────────────┐
                 │   FaizApp   │
                 └──────┬──────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
          ▼             ▼             ▼
      Transport      Services     Scheduler
          │             │
          └──────┬──────┘
                 ▼
            Repositories
                 │
                 ▼
             PostgreSQL
```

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

The Wiki will grow together with the implementation.

### Architecture

- Architecture Overview
- Project Structure
- Data Flow
- Architecture Decisions

### Business Logic

- Roles
- Registration
- Photo Lifecycle
- Merch Accounting
- Verification & Corrections

### Database

- Database Overview
- Entities
- Schema

### Development

- Local Development
- Configuration
- CI/CD
- Testing

### Operations

- Plans
- Statistics
- Notifications
- Reporting

### Project

- Roadmap
- Development Workflow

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
| Backend | Go |
| Database | PostgreSQL |
| Telegram | Telegram Bot API |
| PostgreSQL Driver | pgx |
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

### Foundation

- [x] Project bootstrap
- [x] Configuration
- [x] Telegram runtime
- [x] CI foundation
- [ ] PostgreSQL foundation
- [ ] Database migrations

### Core Workflow

- [ ] Registration
- [ ] Roles
- [ ] TP assignment
- [ ] Photo ingestion
- [ ] Duplicate detection
- [ ] Merch accounting
- [ ] Dispatcher verification
- [ ] Corrections

### Operations

- [ ] Plans
- [ ] Daily statistics
- [ ] Monthly statistics
- [ ] Notifications
- [ ] Scheduled reports
- [ ] Management reporting

### Future Development

- [ ] Advanced analytics
- [ ] Performance scoring
- [ ] AI-assisted photo analysis
- [ ] Additional interfaces where justified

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
