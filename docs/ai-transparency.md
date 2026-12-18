# Use of AI in development

[← Back to README](../README.md)

AgendaPro Enterprise is a project led by Luander Santos with substantial AI assistance. Anthropic's Claude assisted in implementation, testing and documentation. OpenAI ChatGPT contributed to planning, reviews of exported evidence, troubleshooting and commercial positioning. The disclosure below describes the collaboration so buyers and partners can assess the project accurately.

## Who did what

| Project lead (human) | AI-assisted development (primarily Claude) |
|---|---|
| Product idea, scope and the written specification of each phase | Wrote most of the source code, migrations, tests, scripts and documentation |
| Acceptance criteria and all decisions, including what to defer, what not to change and what counts as passing | Proposed designs, alternatives and diagnoses for the owner to approve |
| Ran the homologation on Windows 11 with the official tooling and reported the results | Ran the test suites on a Linux development stack and recorded the evidence |
| Authorized each release | Prepared each release as a patch, with notes, an update guide and rollback steps |

## Safeguards used

- **Criteria before code.** For methodology changes, the pass criteria were committed before implementation and before execution.
- **No invented results.** Every result is recorded by tooling and validated by a separate validator that classifies each outcome. Emulated and real runs are labelled separately.
- **Failures stay visible.** Known failures (L26, L18T) are kept as documented results instead of being redefined.
- **Evidence hygiene.** Automated sanitization is designed to remove known credentials and sensitive values. Raw evidence is not included in this public showcase.

## Limits of this approach

- AI-written code can contain mistakes that tests do not catch. **No independent third-party code review, security audit or penetration test has been done yet.** One is planned before production (see [status-and-roadmap.md](status-and-roadmap.md)).
- Any acquirer should run its own technical due diligence. A controlled review may be arranged with qualified buyers, subject to confidentiality terms.
