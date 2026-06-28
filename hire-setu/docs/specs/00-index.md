# HireSetu Specs — Index

These specs are the source of truth for what HireSetu does and how it's built. Code is written against specs, reviewed against specs, tested against specs. When a spec and the code disagree, one of them is wrong and we fix it.

---

## Reading Order

Read top to bottom. Each spec builds on the ones above it.

| # | Spec | What it covers |
|---|------|----------------|
| 01 | [Principles](01-principles.md) | The non-negotiable engineering rules — SOLID, clean code, decoupling |
| 02 | [MVP Scope](02-mvp-scope.md) | What we're building, what we're deferring |
| 03 | [Domain Model](03-domain-model.md) | The business concepts — entities, value objects, events |
| 04 | [Use Cases](04-use-cases.md) | The orchestration layer — one per user-facing operation |
| 05 | [Ports & Contracts](05-ports-contracts.md) | All abstract interfaces — the key architectural artifact |
| 06 | [Configuration](06-configuration.md) | Every configurable knob, where it lives, how it's loaded |
| 07 | [Data Model](07-data-model.md) | SQLite schema, table definitions, migration policy |
| 08 | [Telegram Intake](08-telegram-intake.md) | How hiring managers raise requisitions via the bot |
| 09 | [JD Generation](09-jd-generation.md) | LLM prompt contract for job descriptions |
| 10 | [Portal Publishing](10-portal-publishing.md) | Google for Jobs + the pattern for future portals |
| 11 | [Channels & Notifications](11-channel-notifications.md) | Resend + Telegram, routing, templates |
| 12 | [Resume Screening](12-resume-screening.md) | LLM scoring contract, bias mitigations |
| 13 | [Recruiter Dashboard](13-recruiter-dashboard.md) | The Next.js app + API contract |
| 14 | [Coding Standards](14-coding-standards.md) | Day-to-day conventions — naming, imports, tests, git |

---

## How Specs Drive Development

```
1. Spec exists  →  describes the feature in plain language
2. Tests written against the spec
3. Implementation written until tests pass
4. Code review checks: does the code match the spec?
5. Spec updated if requirements changed; never silently diverge
```

No code without a spec. No spec without principles.

---

## Spec Conventions

- **Numbered files.** Reading order matters.
- **Plain language.** Specs are read by everyone — engineers, designers, founders. No jargon without a definition.
- **What and why, not how.** Implementation details belong in the code. Specs are stable; code changes.
- **Cross-link freely.** Specs reference each other when concepts overlap. Use relative links.
- **One concept per spec.** Don't pile features into a single file.

---

## When to Update a Spec

Update the relevant spec when:
- A decision changes (e.g., we pick a different LLM provider)
- A new use case is added
- A new port or adapter is introduced
- The MVP scope shifts (in or out)

Don't update specs to reflect bugs being fixed or implementation refactors — those don't change behavior, so the spec didn't lie.

---

## When to Add a New Spec

Add a new spec when:
- A feature is large enough to deserve its own document (e.g., a future Referral System)
- An architectural decision is non-obvious (write an ADR — Architecture Decision Record — in `docs/decisions/`)

Don't add a spec for every small change. The signal-to-noise ratio of this folder matters.

---

## Related Documents

- [../architecture.md](../architecture.md) — high-level architecture overview (the explainer, not a spec)
- `docs/decisions/` — ADRs (future) for non-obvious choices
- `README.md` (root) — quickstart for running the app locally
