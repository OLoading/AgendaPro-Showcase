# Architecture

[← Back to README](../README.md)

![High-level architecture](../assets/architecture.svg)

> The diagram shows the **target** cloud setup. All components except the external providers are built and tested on local stacks. **Nothing has been deployed to the cloud yet.**

## Request path

1. **Browser.** The single-page app is static: HTML, CSS and vanilla JavaScript. It has a strict Content-Security-Policy and Subresource Integrity. The build refuses to embed any secret or service-level key.
2. **API gateway.** In the target client-to-API path, a Cloudflare Worker with Durable Objects receives the application’s API calls. Direct Auth access remains a documented risk pending mitigation and cloud validation. It:
   - allows only known routes;
   - applies rate limits per IP, verified user, business, category and globally, with burst and sustained windows;
   - answers 429 with `Retry-After`;
   - fails safe if the counter is unavailable;
   - forwards the request with a gateway secret. The backend key stays on the server.
3. **Supabase.**
   - Auth issues JWT sessions and supports MFA. Each business can make MFA mandatory.
   - PostgREST exposes only the `public` schema. A pre-request check can require the gateway secret, which closes the direct path to the data API.
4. **PostgreSQL** decides. Every rule that matters is enforced here, so a modified client cannot bypass it.

## Design decisions

| Topic | Decision | Why |
|---|---|---|
| Multi-tenancy | `business_id` on every business table and composite foreign keys `(business_id, id)` | Prevents links across businesses even with valid ids |
| Authorization | Row Level Security that denies by default. Critical writes only through `SECURITY DEFINER` functions that check the role | Direct INSERT or UPDATE from a client cannot bypass the rules |
| Booking conflicts | `EXCLUDE USING gist` on professional and time range (cancelled bookings ignored) | Atomic under concurrency: no double booking |
| Preparation buffer | `occupied_until = ends_at + buffer`, computed by a trigger | Keeps the constraint expression immutable |
| Idempotency | Unique `(business_id, idempotency_key)` plus handling of races | Retries never duplicate a booking |
| Time zones | `timestamptz` in UTC; working hours in minutes of the day, in the business's IANA zone | Correct for every Brazilian time zone |
| Money | Integer cents; immutable ledger; compensating reversals | No floating point; full audit trail |
| Quotas | Monthly counter with `SELECT … FOR UPDATE` | Exact limit under concurrency |
| Webhooks | Unique `(provider, event_id)`, ordered by `occurred_at`, HMAC signature | Duplicate or out-of-order events never roll state back |
| Reminders | Outbox kept up to date by triggers; workers use `FOR UPDATE SKIP LOCKED` | No duplicate sends across workers |
| Audit | Generic trigger, minimal diff, masked personal data, immutable table | Traceability without leaking personal data |
| Platform admin | Requires MFA level `aal2`; no access to end-client data | Least privilege for the operator |
| API abuse | Request counting in the gateway, outside the database transaction | Refused calls are still counted (see L26 in the test results) |

## Front-end modes (same source code)

| Mode | Storage | Authentication |
|---|---|---|
| Integrated | Supabase (RLS + server functions) | Supabase Auth + MFA |
| Local demo | Browser memory, with a clearly labelled demo company | None |
| Claude-Artifact validation | Artifact storage (fictitious scenario) | None |

The screenshots in this repository come from the **local demo** mode, so that no real data appears.

## Data domains

- **Identity and tenancy:** businesses, profiles, memberships, invitations, platform admins.
- **Catalogue and team:** services, professionals, service eligibility, working hours, blocked times, holidays.
- **Scheduling:** clients, appointments, status history.
- **Finance:** payments, payment intents, payment resolutions, balances view.
- **SaaS:** plans, entitlements, subscriptions, license grants, usage counters, webhook events.
- **Communication:** notification jobs (outbox).
- **Governance:** audit logs, consent records, privacy requests, schema migrations.
