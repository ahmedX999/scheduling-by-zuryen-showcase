# Scheduling by Zuryen

A scheduling web app, built end to end: hosts publish their availability, guests pick a
time in their own time zone and book. It is live and in use.

**Live app:** <https://scheduling.zuryen.de>

> This repository is a **showcase**. It describes the product, the design and the
> engineering decisions. The source code is private.

| Guest picks a time | Host manages bookings |
|---|---|
| ![Picking a time](screenshots/03-pick-a-time-light.png) | ![Bookings dashboard](screenshots/04-dashboard-bookings-light.png) |

## What it does

**For guests**
- Pick a day and a time shown in their own time zone, with the zone changeable.
- Book without an account. A confirmation email carries a calendar invite.
- Move or cancel from a private link, or find a lost link by email.

**For hosts**
- Weekly availability in the host's own time zone, with time off.
- Several event types, each with its own length, buffers, minimum notice, booking window and change cutoff.
- Optional approval before a booking is confirmed.
- A bookings dashboard with search, filters, sorting and a "waiting for guest" view.
- Email reminders before each meeting, for the guest, the host or both.
- Short booking links, and sending a booking link by email.

**For the operator**
- Admin pages for features, limits, sign-up mode, reminders, data retention and people, with a history of changes.
- Invite-only or open sign-up, and email-verified accounts.
- Account data export and account deletion, plus privacy and terms pages.

## Screens

| | Light | Dark |
|---|---|---|
| Home | ![](screenshots/01-home-light.png) | ![](screenshots/01-home-dark.png) |
| Host page | ![](screenshots/02-host-page-light.png) | ![](screenshots/02-host-page-dark.png) |
| Event types | ![](screenshots/05-event-types-light.png) | ![](screenshots/05-event-types-dark.png) |
| Availability | ![](screenshots/06-availability-light.png) | ![](screenshots/06-availability-dark.png) |
| Settings | ![](screenshots/07-settings-light.png) | ![](screenshots/07-settings-dark.png) |
| Admin | ![](screenshots/08-admin-light.png) | ![](screenshots/08-admin-dark.png) |

The screenshots use a demo host (John Doe) and made-up guests.

## Architecture at a glance

### 1. System and deployment

One container serves both the website and the API. The database is plain PostgreSQL, so
the host can change without touching the code.

```mermaid
flowchart LR
    Guest(["Guest"]) --> CF
    Host(["Host / operator"]) --> CF
    CF["Cloudflare<br/>DNS, TLS, Turnstile bot check"] --> App
    subgraph Render["Render"]
        App["Docker container<br/>React website + Python API<br/>+ background worker for<br/>reminders and queued email"]
    end
    App --> DB[("PostgreSQL<br/>Supabase")]
    App --> Mail["Zuryen Mail<br/>(shared email service<br/>for all Zuryen projects)"]
    App -. errors, PII scrubbed .-> Sentry["Sentry"]
    GH["GitHub Actions<br/>daily backup"] --> DB
    GH --> R2[("Cloudflare R2<br/>encrypted backups")]
```

### 2. Application layers

Imports only point inward, toward the domain. A test fails the build if that breaks.

```mermaid
flowchart TB
    Web["web<br/>HTTP routes, validation, sessions"] --> Services
    Services["services<br/>use cases: book, move, cancel, remind"] --> Domain
    Services --> Ports["ports<br/>interfaces"]
    Domain["domain<br/>pure scheduling rules, standard library only"]
    Ports --> Domain
    Adapters["adapters<br/>PostgreSQL, email, bot check"] -. implement .-> Ports
```

### 3. Making a booking

```mermaid
sequenceDiagram
    actor G as Guest
    participant W as Website
    participant A as API
    participant D as Domain rules
    participant DB as PostgreSQL
    participant Q as Email queue
    G->>W: open the host's booking page
    W->>A: get open slots (date range)
    A->>DB: weekly rules, time off, bookings
    A->>D: expand rules, remove clashes and buffers
    D-->>A: open slots (UTC)
    A-->>W: slots, shown in the guest's time zone
    G->>W: pick a time, enter name and email
    W->>A: book this slot
    A->>DB: re-check and store in one transaction
    alt slot taken meanwhile
        DB-->>A: clash
        A-->>W: refused, pick another time
    else free
        A->>Q: confirmation email with calendar invite
        A-->>W: confirmed, private link to move or cancel
    end
```

### 4. Life of a booking

```mermaid
stateDiagram-v2
    [*] --> Confirmed: event type needs no approval
    [*] --> Pending: event type needs approval
    Pending --> Confirmed: host approves
    Pending --> Declined: host declines
    Pending --> Expired: no answer in time
    Confirmed --> Confirmed: moved to a new time
    Confirmed --> Cancelled: guest or host cancels
    Declined --> [*]
    Expired --> [*]
    Cancelled --> [*]
```

### 5. Data model

```mermaid
erDiagram
    ACCOUNT ||--|| HOST : "signs in as"
    ACCOUNT ||--o{ SESSION : has
    HOST ||--o{ WEEKLY_WINDOW : "is available"
    HOST ||--o{ TIME_OFF : takes
    HOST ||--o{ EVENT_TYPE : offers
    EVENT_TYPE ||--o{ BOOKING : receives
    BOOKING ||--o{ BOOKING_EVENT : "history of"
    BOOKING ||--o{ CHANGE_REQUEST : "may have"
    BOOKING ||--o{ EMAIL_OUTBOX : "queues"
```

### 6. Quality pipeline

Every push runs these checks. Releases are deployed by hand, after they pass.

```mermaid
flowchart LR
    Push["git push"] --> Py
    Push --> Fe
    Push --> E2E
    subgraph Py["Backend"]
        direction TB
        P1["Ruff lint + format"] --> P2["mypy"] --> P3["pytest<br/>95% coverage gate"]
    end
    subgraph Fe["Frontend"]
        direction TB
        F1["ESLint + Prettier"] --> F2["TypeScript"] --> F3["API types match OpenAPI"] --> F4["Vitest<br/>95% coverage gate"] --> F5["Build"]
    end
    subgraph E2E["Browser"]
        direction TB
        B1["Playwright journeys"] --> B2["Accessibility, layout,<br/>security headers"]
    end
    Py --> Ship["Ready to release"]
    Fe --> Ship
    E2E --> Ship
```

## Engineering highlights

- **Clean architecture, enforced.** The scheduling rules live in a pure Python core that
  imports no framework, driver or provider. An automated test fails the build if that
  layering is broken. The diagrams above and [docs/architecture.md](docs/architecture.md) show how.
- **Time handled carefully.** All arithmetic runs in UTC, and "9:00" stays 9:00 local
  across daylight saving changes, in the host's zone and in the guest's.
- **Tested hard.** 95% or more line and branch coverage is a gate, not a goal. Browser
  tests (Playwright) cover booking, rescheduling, accounts, security headers, layout and
  accessibility.
- **Typed end to end.** The API publishes an OpenAPI contract and the React frontend
  generates its types from it, so a mismatch is a compile error.
- **Security basics done properly.** Hashed passwords with a breached-password check, bot
  checks on sign-up, rate limits, a strict Content Security Policy checked in every browser
  test, and personal data scrubbed from error reports.
- **Plain SQL migrations** on PostgreSQL, and no vendor lock-in: the database is just
  PostgreSQL.
- **Lean to run.** One container, health checks, a worker for reminders and email, and
  a documented path to a single server if usage grows.
- **Infrastructure as code.** Docker for containerization, Terraform for provisioning, Ansible for configuration and Kubernetes for orchestration.

## Tech stack

| Area | Choices |
|---|---|
| Backend | Python 3.14, FastAPI, SQLAlchemy Core, Alembic, psycopg |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Data | PostgreSQL (Supabase as plain Postgres) |
| Quality | pytest, Ruff, mypy, Vitest, Playwright, ESLint |
| Delivery | Docker, Kubernetes, Terraform, Ansible, Render, Cloudflare, Sentry |
| Email | Zuryen Mail, the in-house email service used by all Zuryen projects |

## Roadmap

Calendar sync (Google and others) is not built yet.

## About

Built by [@ahmedX999](https://github.com/ahmedX999) as part of the Zuryen project family.

Copyright © Zuryen. All rights reserved. The screenshots and text here may be shared
with credit. The source code is not published.
