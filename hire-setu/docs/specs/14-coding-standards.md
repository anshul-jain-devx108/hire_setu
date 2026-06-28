# Coding Standards

This document defines the everyday conventions that keep HireSetu's code consistent and pleasant to work in. It complements [01-principles.md](01-principles.md) — principles are the *why*, this is the *how*.

The rule of thumb: **another engineer should be able to open any file in this repo and find it familiar.**

---

## Languages and Versions

- **Python 3.12+** for the backend (`src/`)
- **TypeScript 5+** for the frontend (`frontend/`)
- **YAML** for configuration

Pin versions in `pyproject.toml` and `package.json`. Renovate-bot upgrades are reviewed, not auto-merged.

---

## Python Conventions

### Type Hints Are Mandatory

Every function signature, every dataclass field, every return type. No `Any` without a comment explaining why. `from __future__ import annotations` at the top of every file.

The codebase is checked with **mypy** in strict mode. CI fails on type errors.

### Naming

| Thing | Convention | Example |
|-------|-----------|---------|
| Module / file | `snake_case.py` | `raise_requisition.py` |
| Class | `PascalCase` | `RequisitionRepository` |
| Function / variable | `snake_case` | `generate_job_description()` |
| Constant | `SCREAMING_SNAKE_CASE` | `DEFAULT_TIMEOUT_SECONDS` |
| Port interface | `I` + `PascalCase` | `IJobPortalAdapter` |
| Private | leading underscore | `_validate_payload()` |
| Test function | `test_<what>_<expected>` | `test_approve_rejects_draft_requisition` |

### Imports

Order, separated by blank lines:
1. Standard library
2. Third-party
3. Internal (`src.*`)

Always absolute imports inside `src/` — no relative imports. Reason: refactoring-friendly, no ambiguity about what's imported.

### Docstrings

Used sparingly, only when behavior isn't obvious from the signature and body.

- Public functions get a one-liner if the name doesn't say it all
- Classes get a one-paragraph "what this represents"
- Ports get full docstrings — they're contracts
- Internal helpers don't get docstrings unless they do something surprising

Never restate the type signature in the docstring.

### Errors

- Define a small set of typed exceptions per bounded context (in `domain/<context>/exceptions.py` or `application/exceptions.py`)
- Raise the most specific exception you can
- Never raise `Exception` or generic `RuntimeError` for expected failures
- Never catch `Exception` — catch what you handle, let the rest propagate
- Never return `None` to indicate failure — raise

### Async

- Use `async`/`await` consistently in the application and infrastructure layers
- The domain layer is sync — domain methods don't await anything (they're pure)
- Use `asyncio.gather` for true parallelism; don't await sequentially when independent

### Dataclasses vs. Pydantic

- **Domain entities and value objects** → `@dataclass(frozen=True)` (or plain classes with `__slots__`) — pure Python, no framework
- **DTOs at boundaries** (API requests/responses, LLM outputs) → Pydantic models — validation matters here
- **Settings** → Pydantic `BaseSettings`

The domain doesn't import Pydantic. Period.

### Logging

- Use the standard `logging` module configured at startup
- Get a logger via `logger = logging.getLogger(__name__)`
- No `print()` in production code
- Log levels:
  - `DEBUG` — verbose traces, off in production by default
  - `INFO` — normal flow milestones
  - `WARNING` — handled issues that humans should know about
  - `ERROR` — unexpected; needs investigation
  - `CRITICAL` — service-affecting; page someone
- Include structured fields where they help (`logger.info("requisition_raised", extra={"requisition_id": rid})`)
- Never log secrets, full resumes, full JD text, or anything PII

---

## TypeScript Conventions

### Strictness

- `strict: true` in `tsconfig.json`
- No `any` without a comment
- No `as` casts without a comment
- ESLint + Prettier, opinionated, no manual formatting debates

### Naming

| Thing | Convention | Example |
|-------|-----------|---------|
| File | `kebab-case.tsx` (components) / `camelCase.ts` (utils) | `application-detail.tsx`, `formatDate.ts` |
| Component | `PascalCase` | `ApplicationDetail` |
| Hook | `use<Name>` | `useApplications` |
| Type / Interface | `PascalCase` | `ApplicationResponse` |
| Constant | `SCREAMING_SNAKE_CASE` | `POLL_INTERVAL_MS` |

### Component Rules

- One component per file
- Component file co-locates its types and small helpers
- Shared components in `components/ui/` (shadcn) or `components/<domain>/`
- Server components by default; `"use client"` only when actually needed

### Data Fetching

- All API calls go through `lib/api.ts` (typed client)
- TanStack Query for caching, polling, refetch
- Zod schemas validate every API response — backend can't accidentally break the frontend silently

---

## Testing Conventions

- **Pytest** for Python, **Vitest** for TypeScript
- Test file mirrors source path: `src/domain/job/entities.py` ↔ `tests/unit/domain/job/test_entities.py`
- One test per behavior — not one test per method
- Test names read like sentences: `test_publishing_requires_approved_jd`
- Arrange / Act / Assert structure, with a blank line between each
- **No mocks in unit tests** — use in-memory fakes (real implementations of ports backed by dicts/lists)
- Mocks (or `respx`/`httpx_mock`) are fine in adapter tests
- Snapshot tests for HTML rendering (Google for Jobs page, email templates)

---

## Git Conventions

### Branch Names

- `feat/<short-description>` — new feature
- `fix/<short-description>` — bug fix
- `refactor/<short-description>` — no behavior change
- `chore/<short-description>` — tooling, deps, docs

### Commit Messages

Imperative, single line, under 72 chars:
- `Add Google for Jobs portal adapter`
- `Fix race in screening retry counter`
- `Refactor channel routing into use case`

Body (optional) explains *why*, not *what* — the diff shows what.

### Pull Requests

- Small (under ~400 lines of diff is a good target, not a rule)
- One concern per PR
- Description references the relevant spec (`Implements parts of 10-portal-publishing.md`)
- All tests green, type checks pass, lint clean

---

## File Structure Conventions

### Folder layout for a feature

For each bounded context in `domain/`:
```
domain/<context>/
├── __init__.py        — re-exports the public API
├── entities.py        — entities
├── value_objects.py   — value objects
├── events.py          — domain events
├── repository.py      — repository interface (port)
└── exceptions.py      — typed exceptions
```

For each adapter family in `infrastructure/`:
```
infrastructure/<family>/
├── __init__.py
├── base.py            — shared adapter base (if any)
├── registry.py        — load enabled adapters from config
└── <adapter_name>/    — one folder per concrete adapter
    ├── adapter.py
    └── client.py
```

### `__init__.py` Rules

- Re-export the package's public API
- No logic, no side effects
- A consumer should be able to do `from src.domain.requisition import Requisition` without needing to know which file inside `requisition/` it's defined in

---

## Configuration Discipline

(See [06-configuration.md](06-configuration.md) for the full spec.)

- No literal URLs, timeouts, retries, or thresholds in code — they go in YAML
- Settings flow through the Pydantic `Settings` object
- Secrets via env vars only

---

## Pre-Commit and CI

Local pre-commit hooks run:
- `ruff` (lint + format) for Python
- `mypy` (strict) for Python
- `eslint` and `prettier` for TypeScript
- `pytest -q` for fast unit tests

CI runs:
- Everything above
- Full test suite (unit, integration, contract)
- Build the Docker image
- Verify that the migrations apply cleanly to an empty SQLite db

PRs can't merge with failing CI. No exceptions.

---

## Documentation Conventions

- Specs in `docs/specs/`, numbered (`01-*.md`, `02-*.md`)
- Architectural decisions in `docs/decisions/` (ADRs) — when a non-obvious choice is made, write a short ADR explaining why
- Read me at the root with quickstart commands
- Inline code comments are rare — when present, they explain *why*, not *what*

---

## When These Standards Conflict With Reality

These conventions are defaults. When a real situation makes one of them wrong, the right move is:

1. Make the change you need to make
2. Add a comment explaining why this case is different
3. If the exception keeps recurring, update the standard

What we don't do: silently violate the convention, hope nobody notices.

---

## The Goal

Reading code in this repo should feel like reading code from one author, even when many people contribute. Every file you open feels like the ones you've already seen — same structure, same naming, same patterns. That consistency is what makes a codebase pleasant to work in at year three, not just at month one.
