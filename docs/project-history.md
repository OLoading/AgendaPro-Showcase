# Project history

[← Back to README](../README.md)

Version control starts at **v3.1.0**. Earlier phases are not part of this history. Dates come from the release tags.

| Version | Date | Focus |
|---|---|---|
| v3.1.0 | 13 Dec 2026 | Homologation baseline: front end, Supabase backend and the test suite. Security hardening migration: mandatory MFA option, rate limiting, server functions for the front end. Real authentication in the front end, with role-based permissions, team management, plans and MFA |
| v3.2.0 | 13 Dec 2026 | Installation, credentials and security documentation; first homologation report |
| v3.3.0 | 14 Dec 2026 | Local stack with the official Supabase Auth and PostgREST; session revocation and data retention; integration suites L01–L26 and real-browser end-to-end tests E01–E15 |
| v3.3.1 | 14 Dec 2026 | Windows homologation scripts with the official Supabase CLI; configuration validated by the CLI |
| v3.3.2 | 14 Dec 2026 | Fixes from the first real Windows homologation: UTF-8 handling, atomic reports, process isolation, protection of other projects on the same machine, update with backup and rollback |
| v3.4.0 | 15 Dec 2026 | **API protection gateway** (Cloudflare Workers + Durable Objects) and database check of the gateway secret. Cloud architecture, deployment, cost and rollback documentation. CI |
| v3.4.1 | 16 Dec 2026 | Compatibility with Windows Smart App Control: a pure-Python PostgreSQL driver for the homologation tools, with classified failures |
| v3.4.2 | 16 Dec 2026 | Gateway hardening; deterministic end-to-end readiness; single sanitization of all evidence; cloud verifier N01–N12 |
| v3.4.3 | 16 Dec 2026 | Session lifecycle: race-free sign-out with MFA, out-of-order auth events, local, global and other-device sign-out; new session test suite |
| v3.4.4 | 17 Dec 2026 | Reliable homologation: disposable project for interruption tests, readiness checks before suites, clear separation of passed, failed, interrupted, blocked and not executed |
| v3.4.5 | 17 Dec 2026 | Test methodology: the availability scenario was split in three (HTTP contract during the outage, after it is established, and recovery with idempotency). Criteria were committed **before** implementation and execution |

## How the project is run

- Each version is a patch over the previous tag, with release notes, an update guide and rollback instructions.
- Every release report separates what was executed from what was emulated, owner-reported or not executed.
- Failing scenarios stay visible across versions instead of being re-scoped.
