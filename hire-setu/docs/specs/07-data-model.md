# Data Model

This document defines how domain entities are persisted. The database is SQLite for MVP. The schema is designed to be ORM-agnostic — the domain doesn't know about it, and adapters translate between rows and entities.

---

## Guiding Decisions

- **SQLite for MVP.** A single file, zero ops, perfectly adequate for one company's hiring volume.
- **Microsoft SQL Server as the post-MVP target.** The schema is designed to translate cleanly — types, constraints, and indexes are chosen so the migration is a connection-string swap plus migration replay, not a redesign.
- **ULIDs/UUID-v7 for IDs.** Time-sortable, globally unique, no central counter needed. Stored as `TEXT` in SQLite, `NVARCHAR(26)` (ULID) or `UNIQUEIDENTIFIER` in SQL Server — the adapter decides.
- **Timestamps in UTC.** Always. Display layer handles local time. SQLite uses ISO 8601 strings; SQL Server uses `DATETIME2`.
- **Soft delete by status, not by `deleted_at`.** Hiring artifacts are auditable — we don't delete, we close.
- **JSON columns kept small and append-rarely.** SQLite stores JSON as `TEXT`; SQL Server uses `NVARCHAR(MAX)` with `OPENJSON` for queries when needed.
- **No SQLite-only features.** No `INTEGER PRIMARY KEY AUTOINCREMENT`, no SQLite-specific date functions in app code. Everything stays in standard SQL.
- **Migrations from day one.** Alembic-managed, even on SQLite, so the SQL Server path is friction-free.

---

## Entity-to-Table Mapping

Every domain entity maps to one primary table. Value objects either become columns or, when complex, their own tables. Events have their own append-only table.

```
Requisition          → requisitions
RequisitionReview    → requisition_reviews (history of HR decisions, one per cycle)
HiringManager        → hiring_managers
HRReviewer           → hr_reviewers
Job                  → jobs
JobDescription       → job_descriptions (versions per job)
PortalPosting        → portal_postings (many per job)
Candidate            → candidates
Resume               → resumes
Application          → applications
ScreeningResult      → screening_results
Employee             → employees (referral directory)
ReferralInvitation   → referral_invitations (many per job)
Referral             → referrals
Reward               → rewards
Notification         → notifications (audit trail)
DomainEvent          → domain_events (append-only)
```

---

## Tables

### `requisitions`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | ULID |
| `hiring_manager_id` | TEXT, FK → hiring_managers.id | |
| `role_title` | TEXT, not null | |
| `collar_type` | TEXT, not null | enum: white \| blue |
| `department` | TEXT | |
| `location_city` | TEXT, not null | |
| `location_country` | TEXT, not null | |
| `location_remote` | BOOLEAN | |
| `employment_type` | TEXT | enum |
| `experience_min_years` | INT | |
| `experience_max_years` | INT | |
| `skills` | TEXT (JSON array) | normalized to a separate table if needed later |
| `headcount` | INT, not null | |
| `budget_min` | INT | |
| `budget_max` | INT | |
| `budget_currency` | TEXT | ISO 4217 |
| `urgency` | TEXT | enum |
| `notes` | TEXT | |
| `status` | TEXT, not null | enum: draft, submitted, hr_reviewing, approved, rejected_by_hr, published, closed |
| `last_rejection_reason` | TEXT | latest reason if currently in rejected state |
| `created_at` | TIMESTAMP, not null | |
| `updated_at` | TIMESTAMP, not null | |

**Indexes:** `(status)`, `(hiring_manager_id)`, `(created_at)`.

---

### `requisition_reviews`

Append-only history of HR review decisions per requisition. One row per decision (approve or reject).

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `requisition_id` | TEXT, FK → requisitions.id, not null | |
| `hr_reviewer_id` | TEXT, FK → hr_reviewers.id, not null | |
| `decision` | TEXT, not null | enum: approved, rejected |
| `reason` | TEXT | required when decision = rejected |
| `decided_at` | TIMESTAMP, not null | |

**Indexes:** `(requisition_id, decided_at DESC)`.

A requisition's review history is its full ordered list of these rows.

---

### `hr_reviewers`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `name` | TEXT, not null | |
| `email` | TEXT | |
| `telegram_handle` | TEXT, unique | |
| `active` | BOOLEAN | |
| `created_at` | TIMESTAMP | |

---

### `hiring_managers`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `name` | TEXT, not null | |
| `department` | TEXT | |
| `telegram_handle` | TEXT, unique | nullable; primary identifier for MVP |
| `email` | TEXT | |
| `created_at` | TIMESTAMP | |

---

### `jobs`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `requisition_id` | TEXT, FK → requisitions.id, unique | one active job per requisition |
| `slug` | TEXT, unique, not null | public URL slug |
| `status` | TEXT, not null | enum: draft, jd_ready_for_hr_review, jd_approved, published, closed, jd_generation_failed |
| `published_at` | TIMESTAMP | |
| `closed_at` | TIMESTAMP | |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

**Indexes:** `(status)`, `(slug)`.

---

### `job_descriptions`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `job_id` | TEXT, FK → jobs.id, not null | |
| `version` | INT, not null | starts at 1, increments on edits |
| `summary` | TEXT, not null | |
| `responsibilities` | TEXT (JSON array) | |
| `requirements` | TEXT (JSON array) | |
| `nice_to_haves` | TEXT (JSON array) | |
| `benefits` | TEXT (JSON array) | |
| `generated_by` | TEXT | `ai` \| `human` |
| `llm_provider` | TEXT | nullable |
| `llm_model` | TEXT | nullable |
| `created_at` | TIMESTAMP | |

**Indexes:** `(job_id, version)` unique.

Only the latest version is the "active" description; older versions retained for audit.

---

### `portal_postings`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `job_id` | TEXT, FK → jobs.id, not null | |
| `portal_name` | TEXT, not null | e.g., `google_for_jobs` |
| `status` | TEXT, not null | enum: pending, success, failed |
| `public_url` | TEXT | on success |
| `external_id` | TEXT | the portal's own ID, if any |
| `failure_reason` | TEXT | on failure |
| `posted_at` | TIMESTAMP | |
| `created_at` | TIMESTAMP | |

**Indexes:** `(job_id)`, `(portal_name, status)`.

One row per (job, portal) attempt. Re-posts insert new rows; we keep history.

---

### `candidates`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `name` | TEXT, not null | |
| `email` | TEXT | |
| `phone` | TEXT | |
| `telegram_handle` | TEXT | |
| `declared_collar_type` | TEXT | self-declared |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

**Indexes:** `(email)`, `(phone)`, `(telegram_handle)`.

At least one of `email`, `phone`, `telegram_handle` must be present — enforced at the repository, not as a DB constraint, because the constraint is a logical OR.

---

### `resumes`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `candidate_id` | TEXT, FK → candidates.id, not null | |
| `storage_reference` | TEXT, not null | opaque ref from `IFileStorage` |
| `original_filename` | TEXT | |
| `mime_type` | TEXT | |
| `size_bytes` | INT | |
| `extracted_text` | TEXT | parsed text, nullable if parsing failed |
| `parse_status` | TEXT | enum: pending, parsed, failed |
| `created_at` | TIMESTAMP | |

**Indexes:** `(candidate_id)`.

---

### `applications`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `candidate_id` | TEXT, FK → candidates.id, not null | |
| `job_id` | TEXT, FK → jobs.id, not null | |
| `resume_id` | TEXT, FK → resumes.id, not null | |
| `referral_id` | TEXT, FK → referrals.id | nullable; set if this application came in via a referral |
| `pipeline_stage` | TEXT, not null | enum: applied, screened, shortlisted, interviewing, offered, hired, rejected, withdrawn |
| `rejection_reason` | TEXT | required when stage = rejected |
| `applied_at` | TIMESTAMP, not null | |
| `updated_at` | TIMESTAMP | |

**Indexes:** `(job_id, pipeline_stage)`, `(candidate_id)`, `(job_id, candidate_id)` unique (one active application), `(referral_id)`.

---

### `screening_results`

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `application_id` | TEXT, FK → applications.id, not null | |
| `score` | INT, not null | 0–100 |
| `rationale` | TEXT, not null | |
| `llm_provider` | TEXT | |
| `llm_model` | TEXT | |
| `created_at` | TIMESTAMP, not null | |

**Indexes:** `(application_id, created_at DESC)`.

Append-only. The latest row is the current score.

---

### `employees`

The directory of existing employees eligible to refer candidates. Seeded from `config/employees.csv` in MVP.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `name` | TEXT, not null | |
| `email` | TEXT, unique | |
| `phone` | TEXT | |
| `telegram_handle` | TEXT, unique | |
| `department` | TEXT | |
| `role_title` | TEXT | |
| `skills` | TEXT (JSON array) | |
| `tags` | TEXT (JSON array) | role-family tags for matching |
| `active` | BOOLEAN | |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

**Indexes:** `(department)`, `(active)`, `(telegram_handle)`, `(email)`.

---

### `referral_invitations`

One row per (employee, job) when an employee is invited to refer.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `employee_id` | TEXT, FK → employees.id, not null | |
| `job_id` | TEXT, FK → jobs.id, not null | |
| `token` | TEXT, unique, not null | the shareable referral token |
| `status` | TEXT, not null | enum: pending, sent, link_opened, referred_at_least_one, expired |
| `channel_used` | TEXT | which channel delivered the invite |
| `sent_at` | TIMESTAMP | |
| `created_at` | TIMESTAMP | |

**Indexes:** `(employee_id, job_id)` unique, `(token)`, `(job_id, status)`.

---

### `referrals`

The link between a referring employee and an application.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `employee_id` | TEXT, FK → employees.id, not null | the referrer |
| `application_id` | TEXT, FK → applications.id, unique not null | one referral per application |
| `invitation_id` | TEXT, FK → referral_invitations.id | nullable; null for manual name-entry referrals |
| `source` | TEXT, not null | enum: link, manual |
| `created_at` | TIMESTAMP | |

**Indexes:** `(employee_id, created_at)`, `(application_id)`.

---

### `rewards`

Created when a referral results in a hire.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `referral_id` | TEXT, FK → referrals.id, unique not null | |
| `employee_id` | TEXT, FK → employees.id, not null | denormalized for fast lookup |
| `amount` | INT, not null | minor units (paise) |
| `currency` | TEXT, not null | ISO 4217 |
| `status` | TEXT, not null | enum: owed, marked_paid |
| `marked_paid_at` | TIMESTAMP | |
| `marked_paid_by` | TEXT | who marked it (HR identity) |
| `created_at` | TIMESTAMP | |

**Indexes:** `(employee_id, status)`, `(status, created_at)`.

---

### `notifications`

Audit trail of every notification sent.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `application_id` | TEXT, FK → applications.id | nullable for broadcasts |
| `event_type` | TEXT, not null | what triggered it |
| `channel_name` | TEXT, not null | e.g., `resend`, `telegram_dm` |
| `status` | TEXT, not null | sent, failed |
| `external_id` | TEXT | message ID from the provider |
| `failure_reason` | TEXT | |
| `payload_preview` | TEXT | first N chars of the rendered message, for debugging |
| `sent_at` | TIMESTAMP | |

**Indexes:** `(application_id)`, `(event_type)`, `(sent_at)`.

---

### `domain_events`

Append-only log of every domain event published.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT, PK | |
| `event_type` | TEXT, not null | e.g., `RequisitionRaised` |
| `aggregate_id` | TEXT, not null | the entity ID |
| `aggregate_type` | TEXT, not null | `Requisition`, `Job`, etc. |
| `payload` | TEXT (JSON), not null | full event data |
| `occurred_at` | TIMESTAMP, not null | |

**Indexes:** `(aggregate_id, occurred_at)`, `(event_type, occurred_at)`.

This table is the system's audit log. Even though our event bus is in-process in MVP, every event is recorded here. When we migrate to a real broker, this table becomes the durable record alongside the broker.

---

## Conventions Across All Tables

- **Primary keys** are string IDs (ULIDs), not autoincrement integers. Easier sharding, no central counter, portable across engines.
- **Timestamps** are stored in UTC. SQLite uses ISO 8601 strings; SQL Server uses `DATETIME2`.
- **JSON columns** (skills, responsibilities, etc.) hold serialized JSON. Fine for MVP volumes; SQL Server supports `OPENJSON` if we ever need to query inside them.
- **Enums** are stored as short strings with `CHECK` constraints. Both engines support this and it's the most portable choice.
- **Foreign keys** are declared on every relation. SQLite enforcement is opt-in (we enable it via PRAGMA at connection time); SQL Server enforces by default.
- **No vendor-specific types** in domain-facing tables. Identity, hierarchyid, and rowversion are not used.

---

## Migrations

- Tool: **Alembic** (works with SQLite via SQLAlchemy; works with SQL Server via the `mssql+pyodbc` dialect).
- Location: `src/infrastructure/persistence/migrations/`.
- Every schema change goes through a migration — no manual `ALTER TABLE`.
- Migrations run on app startup in dev; in production they run as a deploy step.
- The `migrations/` folder is committed; the SQLite file is not.
- Each migration is verified against **both** backends in CI (an empty SQLite db and a sql-server test container) to catch dialect drift early.

## Path to SQL Server

When we cut over:

1. Provision a SQL Server instance and a `hiresetu` database
2. Set `db.backend=sqlserver` and `db.url` to the new connection string
3. Run `alembic upgrade head` against the new database
4. Use a one-time data migration script (in `scripts/`) to copy rows from the old SQLite file to SQL Server
5. Swap the running adapter — same `IRepository` ports, different concrete file

No use case, domain, or test changes. That's the architectural promise.

---

## What's NOT in the Schema

- **No user table for candidates** — candidates aren't users in the auth sense for MVP. They submit a form, we identify them by contact info.
- **No multi-tenant columns** — single company in MVP. When multi-tenant is needed, every table gets a `tenant_id`.
- **No `deleted_at`** — status enums handle "closed" / "withdrawn" semantically.
- **No metrics tables** — analytics is read-side, derived from the operational tables for now.

---

## Why This Shape

The schema is **boring on purpose**. No clever denormalization, no premature optimization, no embedded JSON for things that should be relations (except small lists that are always read-with-parent). The goal is a schema a teammate can read top-to-bottom in five minutes and understand the whole system.

When something legitimately needs to be different (e.g., resume text grows huge), we'll change it then — with a migration, with a reason in the commit message.
