# AgendaPro Enterprise

**Scheduling, client and finance management for service businesses: multi-tenant, built security-first.**

🇧🇷 [Leia em português](README.pt-BR.md)

> [!IMPORTANT]
> **Status: pre-production.** AgendaPro Enterprise has been validated on local development stacks only.
> Cloud homologation has **not** started yet, and the product is **not yet approved for production or commercial use**.
> There are no paying customers and no revenue to date. Every number on this page comes from recorded test runs.
> The project's status page lists what is still open.

This repository is a **showcase**: it presents the product, its architecture and its verified test results.
**The commercial source code is proprietary and is not published here.** See [Notice](NOTICE.md).

**Project lead:** Luander Santos · **Available for acquisition** — [commercial enquiries](docs/acquisition-and-partnership.md).

![AgendaPro dashboard — local demo with synthetic data](assets/screenshots/01-dashboard.png)

*Responsive web application. The screenshot uses fictitious demonstration data; no native mobile app or cloud installation is included in this showcase.*

---

## Contents

- [The problem](#the-problem)
- [The product](#the-product)
- [Key features](#key-features)
- [What sets it apart](#what-sets-it-apart)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Technology](#technology)
- [Verified test results](#verified-test-results)
- [Project history](#project-history)
- [Current status and open items](#current-status-and-open-items)
- [Demo video](#demo-video)
- [Built with AI: transparency](#built-with-ai-transparency)
- [Acquisition and partnership](#acquisition-and-partnership)

---

## The problem

Small and mid-sized service businesses, such as beauty salons and barbershops, often run their day on chat messages, paper books and spreadsheets. That causes double bookings and missed appointments. It also leaves an unclear picture of what was actually received.

Off-the-shelf tools often treat the booking rules as "front-end validation". Under real concurrency, with two receptionists, two browser tabs or a retried request, those rules can break silently.

## The product

AgendaPro Enterprise is a B2B SaaS for service businesses. The interface is in Brazilian Portuguese, and the data model is ready for any Brazilian time zone. It combines:

- **Calendar:** day, week, month and list views, with per-professional schedules, breaks, holidays and blocked times.
- **Clients:** history, upcoming visits, contact preferences, and personal-data export and anonymization for the LGPD, Brazil's data-protection law.
- **Finance:** payments, partial payments, reversals and receivables. Money is stored in integer cents in an immutable ledger.
- **Team and roles:** owner, admin, receptionist, professional and financial. Each role sees and does only what it is allowed to.
- **SaaS layer:** plans, quotas, subscriptions and a platform-admin view protected by MFA.

## Key features

| Area | What it does |
|---|---|
| Scheduling | Booking with service duration and preparation buffer. Business and per-professional working hours, holidays and blocks. Status workflow (scheduled, awaiting confirmation, confirmed, in service, completed, no-show, cancelled) with enforced transitions and history |
| Concurrency safety | Double booking is prevented **by the database**, even when 40 sessions try the same slot at once (tested). Idempotency keys make retries safe |
| Clients | Search, profile with history and balances, archive, LGPD data export and anonymization that keeps the financial history |
| Finance | Receipts by payment method, partial payments, compensating reversals, receivables, forecast from future bookings. Ledger entries cannot be edited or deleted |
| Team | Invitations sent to a specific e-mail (only a hash of the token is stored). Five roles. The last active owner cannot be demoted |
| Security | Row Level Security everywhere. Critical writes only through server-side functions. MFA, which each business can make mandatory. Session revocation. Audit log with masked personal data |
| API protection | A dedicated gateway with a route allow-list and rate limits (per IP, user, business, category and global). It answers 429 with `Retry-After` |
| Reminders and webhooks | Reminder outbox with no duplicate sends across workers. Signed, idempotent payment webhooks that tolerate out-of-order events |
| Onboarding | Guided 4-step setup and a clearly labelled demo company |

> Payment-provider, WhatsApp and SMTP integrations are designed but **not yet connected to real providers**. They are planned to start in sandbox mode during cloud homologation.

## What sets it apart

- **Business rules live in the database, not only in the UI.** Booking conflicts are blocked by a PostgreSQL exclusion constraint. Cross-tenant links are blocked by composite foreign keys. Quota limits use row locks. All of these were tested under parallel load.
- **Security is layered and tested.** The layers are Row Level Security that denies by default, functions that check roles, MFA, and a gateway that keeps the backend key off the browser. Each layer has its own automated tests.
- **Test methodology is explicit and honest.** Pass criteria are written down *before* the run, in a separate commit. Each result is labelled *passed*, *failed*, *interrupted*, *blocked* or *not executed*. Failures stay documented and are not hidden or redefined.
- **Built for Brazilian operations.** It handles IANA time zones per business, LGPD workflows and pt-BR money and date formats.

## Screenshots

All screenshots come from the real application interface, captured on 17 Dec 2026 from version 3.4.5. They use the **local demo build** with a fictitious company ("Studio Aurora"). Names, `example.com` e-mails, placeholder phone numbers and amounts are all synthetic. The orange bar at the top is the app's own notice that this is a demo with in-memory data.

| | |
|---|---|
| ![Dashboard](assets/screenshots/01-dashboard.png) **Dashboard:** daily KPIs, upcoming visits, status mix, revenue | ![Weekly calendar](assets/screenshots/02-calendar-week.png) **Weekly calendar:** colour per professional, off-hours shaded |
| ![Bookings list](assets/screenshots/03-calendar-list.png) **Bookings list:** filters by date, status, professional, service | ![New booking](assets/screenshots/04-new-booking.png) **New booking:** free slots, duration, buffer and price |
| ![Clients](assets/screenshots/05-clients.png) **Clients:** search, next visit, history count | ![Client profile](assets/screenshots/06-client-profile.png) **Client profile:** balances, history, LGPD actions |
| ![Services](assets/screenshots/07-services.png) **Services:** price, duration, buffer, eligible staff | ![Team](assets/screenshots/08-team.png) **Team:** schedules, blocks, workload |
| ![Finance](assets/screenshots/09-finance.png) **Finance:** receipts, reversals, receivables (manual entries in demo) | ![Settings](assets/screenshots/10-settings.png) **Settings:** business, hours, holidays, data export |
| ![Onboarding](assets/screenshots/11-onboarding.png) **Onboarding:** guided setup | ![Sign-in](assets/screenshots/14-sign-in.png) **Sign-in** (integrated mode) |

<p>
<img src="assets/screenshots/12-mobile-dashboard.png" alt="Mobile dashboard" width="260">
&nbsp;
<img src="assets/screenshots/13-mobile-calendar.png" alt="Mobile calendar" width="260">
</p>

*Mobile layout (390 px wide).*

## Architecture

![High-level architecture](assets/architecture.svg)

The browser never talks to the backend directly in the target setup. A Cloudflare Worker gateway enforces route rules and rate limits, then forwards the request to Supabase, where PostgreSQL has the final say on every rule.

The gateway, the database and the functions are built and tested locally. The cloud deployment shown is the **target** and has not been deployed yet. Details: [docs/architecture.md](docs/architecture.md).

## Technology

| Layer | Stack |
|---|---|
| Front end | Vanilla JavaScript single-page app (no framework), strict Content-Security-Policy and Subresource Integrity, `supabase-js` vendored (no CDN), per-environment build in Python |
| Backend | Supabase: PostgreSQL (11 versioned migrations, RLS, constraints, triggers, `SECURITY DEFINER` RPCs), Auth with MFA, PostgREST, Edge Functions in TypeScript |
| API gateway | Cloudflare Workers + Durable Objects (SQLite storage), tested locally on `workerd` via Wrangler |
| Testing | Python + Playwright (end-to-end in a real browser), PostgreSQL scenario suite, Node test runner, evidence validator and sanitizer |
| Tooling | Windows 11 scripts (PowerShell 7/5.1) with the official Supabase CLI and Docker; Linux development stack; SHA-256-checked patches with rollback |

## Verified test results

Latest full regression: **17 Dec 2026, version 3.4.5**, Linux development stack. The stack ran PostgreSQL 16.15 with the official Supabase Auth and PostgREST. Some parts were emulated, and each suite is labelled with its nature.

| Result | Count |
|---|---|
| Passed | **375** |
| Failed | **1** (L26: known limitation, documented below) |
| Not executed | **1** (N12: can only run against a hosted cloud project) |
| **Total checks** | **377** |

Highlights:

- **96/96** database scenarios, including 40 parallel sessions racing for one slot: 1 booking, 39 rejected.
- **15/15** real-browser end-to-end flows, both directly and through the gateway.
- **17/17** gateway end-to-end checks.
- **15/15** session-lifecycle checks, with network latency and response order controlled, run both directly and through the gateway.

**Documented failures, kept on purpose:**

- **L26:** the database-level rate limiter cannot count refused calls, because they roll back. The fix moves counting to the gateway, outside the database. It passes locally (G04) and is **pending cloud validation**.
- **L18T:** in the owner's Windows run with the official local stack, the development gateway answered HTTP 500 during a forced outage. A 502, 503 or 504 was expected. The criteria were left unchanged.

Full breakdown, owner-reported Windows results and how to verify: [docs/test-results.md](docs/test-results.md).

## Project history

Version control starts at v3.1.0 (13 Dec 2026). The current version is **v3.4.5** (17 Dec 2026), after 11 tagged releases. They cover the database and security foundation, the real Auth integration, the Windows homologation tooling, the API gateway, session-lifecycle hardening and the test-methodology work. Timeline: [docs/project-history.md](docs/project-history.md).

## Current status and open items

- ✅ Built: scheduling, clients, finance, team and roles, plans and quotas, LGPD workflows, audit, MFA, API gateway, reminder and webhook functions.
- ✅ Validated on local stacks (Linux development, plus owner-run Windows 11 with the official Supabase CLI).
- ⏳ **Cloud homologation not started:** a separate Supabase homolog project, Cloudflare gateway, HTTPS and domain, real SMTP, CAPTCHA, and the cloud checks N01–N12.
- ⏳ Payments and WhatsApp in sandbox; backup and restore drill; monitoring; production go-live criteria.
- ⏳ No independent third-party security audit or penetration test yet.

Details and acceptance criteria: [docs/status-and-roadmap.md](docs/status-and-roadmap.md).

## Demo video

A scene-by-scene script for a 3-minute commercial demo is in [docs/demo-video-script.md](docs/demo-video-script.md). *The video itself has not been recorded yet.*

## Built with AI: transparency

AgendaPro was developed by its owner with substantial help from an AI assistant (Anthropic's Claude), which wrote most of the code, tests and documentation. The owner directed the work, set the requirements and acceptance criteria, made the decisions and ran the Windows homologation. OpenAI ChatGPT also supported planning, review of exported test evidence, troubleshooting and commercial positioning.

All test results reported here come from real runs; none were estimated or written by hand. See [docs/ai-transparency.md](docs/ai-transparency.md).

## Acquisition and partnership

The primary opportunity is **acquisition of the product and its transferable rights**, with licensing or co-development proposals considered individually. No ongoing operational commitment is implied.

Technical due diligence may be arranged for qualified buyers, subject to screening, agreed confidentiality terms and controlled access. Full source code and raw evidence are not publicly available. See [docs/acquisition-and-partnership.md](docs/acquisition-and-partnership.md).

**Contact:** Luander2010@outlook.com · https://www.linkedin.com/in/luander-santos-17ba06260/

---

© 2026 Luander Santos. All rights reserved. AgendaPro Enterprise is proprietary software. No license is granted by this repository. See [NOTICE.md](NOTICE.md).
