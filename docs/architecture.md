# Architecture

The app follows a ports-and-adapters (hexagonal) layout. The rule that matters is the
direction of imports: everything points inward, toward the domain.

```mermaid
flowchart LR
    Browser["React website"] -->|JSON API| Web
    subgraph App["Python application"]
        Web["web: HTTP routes"] --> Services
        Services["services: use cases"] --> Domain
        Services --> Ports
        Domain["domain: pure scheduling rules"]
        Ports["ports: interfaces"]
    end
    Adapters["adapters: PostgreSQL, email, Turnstile"] -.implements.-> Ports
    Adapters --> DB[("PostgreSQL")]
    Adapters --> Mail["Zuryen Mail"]
    Worker["worker: reminders and queued email"] --> Services
```

## Layers

| Layer | Job | May import |
|---|---|---|
| domain | Availability, slot generation, conflicts, buffers, time zones | the standard library only |
| ports | Interfaces for storage, email, clocks and bot checks | domain |
| services | Use cases: book, move, cancel, remind, sign up | domain, ports |
| adapters | PostgreSQL, email (Zuryen Mail), bot check | everything inside |
| web | HTTP routes, validation, sessions | services |

`domain`, `ports` and `services` import no frameworks, drivers or providers. A test
checks this on every run.

## How a booking is made

1. The guest's browser asks for open slots for an event type and a date range.
2. The domain expands the host's weekly rules into dated windows in the host's zone,
   converts them to UTC, removes existing bookings with their buffers, and applies the
   minimum notice and booking window.
3. The guest picks a slot. The service re-checks that it is still free, then stores the
   booking in one database transaction. A clash is refused, not overwritten.
4. A confirmation email with a calendar invite is queued. The guest gets a private link
   to move or cancel.
5. The worker sends reminders before the meeting.

## Decisions

- **PostgreSQL only.** No vendor features such as auth, row-level security or realtime,
  so the host can change without touching the code.
- **Configuration through environment variables.** Secrets live only there. The few
  settings the admin pages change are stored in the database and override them.
- **Nothing persistent on local disk,** so the app runs on hosts with ephemeral storage.
- **Small and portable.** Documented limits, health checks and a move path to a single server if usage grows.
- **One API contract.** The frontend types are generated from the OpenAPI file, so the two
  halves cannot drift apart silently.
