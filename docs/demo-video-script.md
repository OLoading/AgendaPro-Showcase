# Demo video script (about 3 minutes)

[← Back to README](../README.md)

**Audience:** prospective acquirers and partners (international).

**Language:** English narration, with the interface in Portuguese and English subtitles on key labels.

**Recording setup:** the local demo build with the fictitious "Studio Aurora" company. Use a 1440 × 900 window, browser zoom at 100%, and notifications off.

> **Honesty rule for the recording:** keep the orange "Demonstração local" bar visible in the app scenes. Do not show real data, terminals, file paths, keys or private evidence. Do not say or imply that the product is in production or has customers.

| # | Time | Screen | Narration | On-screen text |
|---|---|---|---|---|
| 1 | 0:00–0:15 | Title card, then the dashboard | "Service businesses lose money to double bookings, no-shows and unclear cash. AgendaPro Enterprise puts scheduling, clients and finance in one place, and it enforces the rules where they can't be bypassed: in the database." | *AgendaPro Enterprise: scheduling, clients and finance for service businesses* |
| 2 | 0:15–0:35 | Dashboard | "The day at a glance: bookings, receipts, expected revenue, no-show rate and occupancy, filtered by period or professional." | *Daily KPIs* |
| 3 | 0:35–1:05 | Weekly calendar, then "Nova reserva" | "Each professional has their own hours, breaks and blocks. A new booking only offers free slots and includes the service's preparation time. Even if two receptionists click at the same moment, only one booking is accepted. We tested it with 40 parallel sessions." | *No double booking, enforced by the database* |
| 4 | 1:05–1:25 | Clients list, then a client profile | "Every client has a history, balances and the next visit. Data-subject export and anonymization for the LGPD are built in, and the financial history is preserved." | *LGPD-ready* |
| 5 | 1:25–1:45 | Finance | "Receipts by payment method, partial payments and reversals. Money is stored in integer cents, and entries can't be edited or deleted, only reversed. In this demo all entries are manual test entries; payment providers come next, in sandbox." | *Immutable ledger* |
| 6 | 1:45–2:05 | Team, then Settings | "Five roles, from owner to receptionist, each seeing only what it should. Multi-factor authentication can be made mandatory per business." | *Roles · MFA* |
| 7 | 2:05–2:30 | Architecture diagram | "In the target setup, every call goes through a dedicated API gateway on Cloudflare, with rate limits and a route allow-list, before it reaches Supabase and PostgreSQL with row-level security." | *Target architecture: cloud deployment pending* |
| 8 | 2:30–2:50 | Test results table | "The latest regression ran 377 automated checks: 375 passed, one documented failure and one cloud-only check not yet run. We keep failures visible instead of redefining them." | *375 passed · 1 documented failure · 1 cloud-only* |
| 9 | 2:50–3:00 | Contact card | "AgendaPro is ready for cloud homologation. We're looking for an acquirer or partner to take it to market. Qualified buyers can request a controlled technical review under confidentiality terms." | *Luander2010@outlook.com · pre-production, not yet homologated for production* |

## Checklist before publishing the video

- [ ] Every number spoken matches [test-results.md](test-results.md) on the day of recording.
- [ ] The status line "pre-production, not yet homologated for production" appears on screen.
- [ ] Mention AI-assisted development in the video description, with a link to [ai-transparency.md](ai-transparency.md).
- [ ] No real personal data, keys or private paths are visible in any frame.
