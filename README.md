# Scheduling by Zuryen

A scheduling web app, built end to end: hosts publish their availability, guests pick a
time in their own time zone and book. It is live and running on free-tier infrastructure.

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

## Engineering highlights

- **Clean architecture, enforced.** The scheduling rules live in a pure Python core that
  imports no framework, driver or provider. An automated test fails the build if that
  layering is broken. See [docs/architecture.md](docs/architecture.md).
- **Time handled carefully.** All arithmetic runs in UTC, and "9:00" stays 9:00 local
  across daylight saving changes, in the host's zone and in the guest's.
- **Tested hard.** About 95% or more line and branch coverage is a gate, not a goal. Browser
  tests (Playwright) cover booking, rescheduling, accounts, security headers, layout and
  accessibility.
- **Typed end to end.** The API publishes an OpenAPI contract and the React frontend
  generates its types from it, so a mismatch is a compile error.
- **Security basics done properly.** Hashed passwords with a breached-password check, bot
  checks on sign-up, rate limits, a strict Content Security Policy checked in every browser
  test, and personal data scrubbed from error reports.
- **Plain SQL migrations** on PostgreSQL, and no vendor lock-in: the database is just
  PostgreSQL.
- **Runs on free tiers** with documented trade-offs, health checks and a worker for
  reminders and email.

## Tech stack

| Area | Choices |
|---|---|
| Backend | Python 3.13, FastAPI, SQLAlchemy Core, Alembic, psycopg |
| Frontend | React, TypeScript, Vite, Tailwind-style design tokens |
| Data | PostgreSQL (Supabase as plain Postgres) |
| Quality | pytest, Ruff, mypy, Vitest, Playwright, ESLint |
| Delivery | Docker, Render, Cloudflare, Sentry |
| Email | A small in-house mail service, or Resend |

## Roadmap

Calendar sync (Google and others) is not built yet. Planned next: a paid tier and
custom short links.

## About

Built by [@ahmedX999](https://github.com/ahmedX999) as part of the Zuryen project family.

Copyright © Zuryen. All rights reserved. The screenshots and text here may be shared
with credit. The source code is not published.
