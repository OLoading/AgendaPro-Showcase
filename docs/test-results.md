# Verified test results

[← Back to README](../README.md)

This page summarizes recorded test runs of AgendaPro Enterprise. It reports counts and the nature of each suite: whether it ran against real services or emulated components. Raw evidence such as logs, JSON results and diagnostics is **not** published, because it contains environment details. Selected and sanitized evidence may be made available to qualified parties under agreed confidentiality and controlled-access terms (see [How to verify](#how-to-verify)).

Result categories used throughout: **Passed**, **Failed**, **Interrupted**, **Blocked** (a precondition was not met, with a diagnosis), **Not executed**. Blocked or interrupted runs are never counted as passed.

## 1. Latest full regression: v3.4.5 (17 Dec 2026)

- **Environment:** Linux development machine. PostgreSQL 16.15, Supabase Auth v2.177.0 and PostgREST v12.2.3 (official builds). The Supabase API gateway and the functions runtime were emulated. The AgendaPro gateway ran on `workerd`, the open-source Cloudflare Workers runtime, via Wrangler.
- **Run id:** `linux-pilha-20261217-214914`. The run started at 21:49 and finished at 21:54 (UTC−3).
- **Verdict recorded by the validator:** *"evidence complete — homologation NOT approved: 1 failure"*.

| Suite | Nature | Passed | Failed | Not executed |
|---|---|---:|---:|---:|
| Webhook signature | unit | 7 | 0 | 0 |
| Notifications-worker authorization | unit | 7 | 0 | 0 |
| Edge Functions: gateway requirement and new key format | unit | 9 | 0 | 0 |
| API gateway U01–U15 | unit | 15 | 0 | 0 |
| Domain self-tests | unit | 32 | 0 | 0 |
| Integration-suite self-test | unit | 3 | 0 | 0 |
| Database T01–T95 (disposable PostgreSQL + Auth shim) | real (local PostgreSQL) | 96 | 0 | 0 |
| Integration I01–I16 | real (local stack) | 16 | 0 | 0 |
| Integration L01–L26 | real local; L21–L23 use emulated gateway and functions runtime | 27 | **1 (L26)** | 0 |
| End-to-end in a real browser E01–E15 | real local (browser) | 15 | 0 | 0 |
| End-to-end E01–E15 through the API gateway | real local (browser + workerd), simulated edge | 15 | 0 | 0 |
| API gateway end-to-end G01–G16 + G06A | real local (workerd), simulated edge | 17 | 0 | 0 |
| Cloud verifier N01–N12, local self-test | local self-test (the real check needs the cloud) | 11 | 0 | **1 (N12)** |
| Session lifecycle S-A…S-M | real local (browser), controlled latency and response order | 15 | 0 | 0 |
| Session lifecycle S-A…S-M through the gateway | real local (browser + workerd) | 15 | 0 | 0 |
| Artifact build | build | 1 | 0 | 0 |
| Artifact-mode end-to-end: flow, flow2, flow4, flow5 | emulated storage | 56 | 0 | 0 |
| Stand-alone web build: build, CSP, offline behaviour | real local (browser, no backend) | 18 | 0 | 0 |
| **Total** | | **375** | **1** | **1** |

Total checks: **377**.

### Selected database scenarios (from T01–T95)

| Scenario | Expected | Observed |
|---|---|---|
| 40 sessions book the same professional and time at once | 1 success, 39 conflicts | 1 success, 39 conflicts |
| 10 parallel retries with the same idempotency key | 1 record, same id for all | 1 record, 1 distinct id |
| 10 parallel payments of the full balance | 1 success; total = price | 1 success; total correct |
| 5 parallel reversals of the same entry | 1 success, 4 refused | 1 success, 4 refused |
| Business A tries to read or write business B's data | denied / 0 rows | denied / 0 rows |
| Direct INSERT into appointments, bypassing the server function | denied | denied |
| Monthly quota of 5 bookings with 10 parallel attempts | 5 succeed, 5 refused | 5 / 5 |
| 3 parallel reminder workers claim due reminders | no duplicates | 30 claimed, 30 unique |
| Audit log: personal data masked, log immutable | 0 leaks; changes denied | 0 leaks; denied |
| Platform admin without MFA | denied | denied |

## 2. Documented failures and known limitations

These are kept as documented results. The pass criteria were **not** changed to make them pass.

| Item | What happens | Where it stands |
|---|---|---|
| **L26** | The database-level rate limiter cannot count refused calls, because they roll back with the transaction | The fix counts requests in the API gateway, outside the database. It passes locally (gateway check G04) and is **pending cloud validation** (N01–N12). L26 itself stays failed as the record of the database limitation |
| **L18T** (owner's Windows run, v3.4.5) | During a deliberate outage of the data API, the local development gateway (Kong, from the Supabase CLI) answered **HTTP 500**, where 502, 503 or 504 was required | The owner's Windows evidence associates the 500 with the local gateway failing to connect to and resolve the stopped service. The request never reached the database. Kept as a documented failure; the cloud gateway behaviour is a separate open item (B18) |
| **N12** | It checks the native Auth rate limiter on the direct path, which only exists on a hosted Supabase project | Not executed; it belongs to cloud homologation |
| Artifact mode ("flow4") | In the Claude-Artifact validation mode, which has no server and uses shared browser storage, two tabs booking the same slot at once can create two bookings if the lease mechanism is disabled. The test demonstrates this on purpose | Known limitation of that demo mode only. In the integrated mode the database constraint prevents it (scenarios T30–T34). The "without lease" case depends on timing, so the race does not always happen |

## 3. Owner-reported Windows 11 runs

These runs were executed by the owner on Windows 11 with Docker and the official Supabase CLI 3.6.0. The raw evidence is kept privately, and this repository alone cannot verify them.

| Version | Result as reported |
|---|---|
| v3.3.2 | 273 scenarios: 268 passed, 1 failed (L26), 4 not executed (L13, L18, L19, L23, the service-interruption tests). Transcribed from the owner's report without independent re-check |
| v3.4.5 | Interruption tests in a disposable Supabase project: **L18E, L18R, L19 and L23 passed**; **L18T and L26 failed** (see section 2) |

## 4. What has not been tested yet

- Nothing has been executed against a hosted Supabase project or a deployed Cloudflare Worker.
- Real SMTP, CAPTCHA, payment providers and WhatsApp have not been tested; these integrations are not connected yet.
- No load test against cloud infrastructure has been done.
- No independent security audit or penetration test has been done.

## How to verify

For qualified buyers, selected evidence may be reviewed under agreed confidentiality terms and controlled access:

- the run folder `linux-pilha-20261217-214914`, with per-suite JSON results, the validator report and logs;
- the pass criteria document for L18, which was committed before the implementation and the run.

To check that the validator summary you receive is the one this page is based on, compare its SHA-256 with:

| File | SHA-256 |
|---|---|
| `VALIDACAO.json` | `419397b70b6a364ee52f2e45b847cd3576837d4c815de180d16dfa6e8dc57685` |
| `VALIDACAO.md` | `607d0b2b6aade7839be926326acd4140e9d22d78c995399bf1892264f00c5c44` |

A live walkthrough of the local stack may be arranged by agreement.
