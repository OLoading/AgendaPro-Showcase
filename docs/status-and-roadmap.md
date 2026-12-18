# Status and roadmap

[← Back to README](../README.md)

**Current version:** v3.4.5 (17 Dec 2026)

**Stage:** pre-production. Validated on local stacks; cloud homologation not started.

> AgendaPro Enterprise is **not homologated for production** and is **not yet approved for commercial use**. It has no customers and no revenue to date.

## Done

- The product functions shown in the screenshots: scheduling, clients, finance, team and roles, onboarding, settings.
- The database layer: 11 versioned migrations with RLS, constraints, server functions, audit and LGPD workflows.
- Authentication with MFA, which each business can make mandatory, and session revocation.
- The API protection gateway, with unit and end-to-end tests on the local Workers runtime.
- The payment-webhook and reminder-worker functions, with signature, idempotency and authorization tests.
- Homologation tooling for Linux and Windows 11. It sanitizes evidence and classifies every result.

## Open items before production

| # | Item | Notes |
|---|---|---|
| 1 | **Cloud homologation environment** | Separate Supabase homolog project; gateway deployed on Cloudflare; domain, HTTPS and secrets management |
| 2 | **Real authentication e-mail and abuse protection** | Custom SMTP; CAPTCHA on sign-up, sign-in and password reset (requires a front-end change); review of the native Auth limits |
| 3 | **Cloud checks N01–N12** | Including N12 (native Auth rate limit on the direct path) and the L26 mitigation |
| 4 | **Availability behaviour in the cloud (B18)** | HTTP contract and response time while the backend is unavailable, measured in a controlled way; decide whether the app needs its own request timeout |
| 5 | **Payments and WhatsApp in sandbox** | Provider adapters are not built yet; the current webhook is generic (HMAC) |
| 6 | **Backup, restore drill, monitoring, rollback** | Restore into a separate project, then document recovery times |
| 7 | **Independent security review** | No third-party audit or penetration test yet |
| 8 | **Pilot** | Limited pilot with objective exit criteria before any commercial launch |

## Path to market

1. Cloud homologation (items 1–6), with written pass criteria fixed before each run.
2. Security review (item 7).
3. Controlled pilot with a small number of businesses (item 8).
4. Commercial launch, only after the security, homologation and operations criteria are met.
