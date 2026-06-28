# Ports and Contracts

Ports are the abstract interfaces that the application layer depends on. Each port defines *what* a capability does, never *how*. Adapters in `src/infrastructure/` implement these ports.

This is the single most important architectural document. Every external dependency in HireSetu — every database, every API, every LLM — sits behind one of these contracts.

All ports live in `src/application/ports/`, one port per file.

---

## Why Ports

- They let us swap implementations without touching the business logic
- They let us test use cases with in-memory fakes — no mocks, no I/O, no flakiness
- They make adapter contracts explicit — "to add a new portal, implement this interface"
- They protect the domain from the outside world's churn

---

## Port: `IRequisitionRepository`

**Purpose:** Persistence for `Requisition` entities.

**Behaviors:**
- Save a requisition (insert or update by ID).
- Load a requisition by ID — raise `RequisitionNotFoundError` if missing.
- List requisitions, filterable by status and hiring manager.

**Contract notes:**
- All methods are async.
- Returns domain entities, never database rows.
- Implementations must preserve invariants — if persistence partially fails, raise.

---

## Port: `IJobRepository`

**Purpose:** Persistence for `Job` entities.

**Behaviors:**
- Save a job.
- Load by ID.
- Load by public slug (for the public job page).
- List by status, by requisition.

**Contract notes:**
- Job descriptions are loaded together with the job (eager). They're always needed together.
- Portal posting results are loaded together with the job — small enough to be fine.

---

## Port: `ICandidateRepository`

**Purpose:** Persistence for `Candidate` entities.

**Behaviors:**
- Save a candidate.
- Find by contact info (email, phone, or telegram handle) — used for find-or-create.
- Load by ID.

---

## Port: `IApplicationRepository`

**Purpose:** Persistence for `Application` entities.

**Behaviors:**
- Save an application.
- Load by ID.
- List by job, by candidate, by pipeline stage.
- Check for existing active application (candidate + job uniqueness).

---

## Port: `IScreeningResultRepository`

**Purpose:** Persistence for screening results.

**Behaviors:**
- Save a screening result (immutable — only inserts).
- Load latest result for an application.
- List historical results for an application.

---

## Port: `IEmployeeDirectory`

**Purpose:** Read access to the directory of existing employees who can refer candidates.

**Behaviors:**
- List all active employees.
- Load an employee by ID.
- Find an employee by contact (email, telegram handle, or name match) — used when an applicant manually enters a referrer.
- Filter employees by department, skills/tags — used by the referral policy.

**Contract notes:**
- MVP implementation reads from a CSV file (seeded at startup) or a simple table.
- Future implementations sync from an HRIS.
- The directory is read-only from the application's perspective; updates happen via a separate ingest path.

---

## Port: `IReferralPolicy`

**Purpose:** Encapsulates the business rules for who is eligible to refer for a given job and what reward applies.

**Behaviors:**
- `eligible_referrers(job)` — return the list of `Employee`s eligible to refer for this job.
- `reward_for(job, referral)` — return the reward amount (in the appropriate currency).

**Contract notes:**
- The MVP implementation reads matching rules from `config/referral.yaml`.
- Decoupled from the use case so we can A/B test policies or swap to a learned matcher later.

---

## Port: `IReferralInvitationRepository`

**Purpose:** Persistence for `ReferralInvitation` entities.

**Behaviors:**
- Save an invitation.
- Load by ID or by shareable token.
- List invitations by job, by employee.
- Mark invitation status (`SENT`, `LINK_OPENED`, etc.).

---

## Port: `IReferralRepository`

**Purpose:** Persistence for `Referral` entities (the link between a referrer and an application).

**Behaviors:**
- Save a referral.
- Load by ID.
- Load by application ID.
- List referrals by referring employee (for dashboard views).

---

## Port: `IRewardRepository`

**Purpose:** Persistence for `Reward` entities owed to referrers.

**Behaviors:**
- Save a reward.
- Load by ID.
- List by referrer, by status.
- Mark as paid (manual action in MVP).

---

## Port: `IJobPortalAdapter`

**Purpose:** Publish a job to an external portal. The defining port for the multi-portal vision.

**Behaviors:**
- `post_job(job)` — publish the job, return a `PortalPostingResult` (success URL + portal name, or failure with reason).
- `unpublish(posting_id)` — take it down (best-effort; some portals don't support it).
- `name` — a unique identifier (e.g., `"google_for_jobs"`).

**Contract notes:**
- Implementations register themselves via `infrastructure/portals/registry.py`.
- Only adapters listed as enabled in `config/portals.yaml` are loaded.
- Each adapter handles its own retries internally per config policy.
- Failures don't raise — they're returned in the result and recorded on the job.

---

## Port: `IMessagingChannel`

**Purpose:** Send a one-to-one message to a candidate (email, telegram DM, future SMS/WhatsApp).

**Behaviors:**
- `send(recipient, message)` — deliver a rendered message; return a `DeliveryResult`.
- `name` — unique identifier (e.g., `"resend"`, `"telegram_dm"`).
- `supports(contact_info)` — does this channel know how to reach this contact?

**Contract notes:**
- The use case picks the channel based on the candidate's collar type plus channel availability.
- Multiple channels can be tried in fallback order (defined in config).

---

## Port: `IBroadcastChannel`

**Purpose:** Send a one-to-many announcement (Telegram public channel in MVP, Slack/Discord later).

**Behaviors:**
- `broadcast(message)` — post the announcement; return a `BroadcastResult`.
- `name` — unique identifier.

**Contract notes:**
- Separate from `IMessagingChannel` because the semantics differ — broadcasts have no recipient, just a channel.

---

## Port: `ILLMProvider`

**Purpose:** Make a call to a large language model.

**Behaviors:**
- `generate(prompt, schema=None)` — call the model. If a schema is given, the response is forced to match it (via function calling or structured output). Returns the parsed structured object or raw text.
- `name` — unique identifier (e.g., `"microsoft_foundry"`).

**Contract notes:**
- MVP implementation is **Microsoft Foundry (Azure AI Foundry)** — a single adapter under `infrastructure/llm/microsoft_foundry/`.
- Implementations handle their own auth, rate limiting, retries.
- Token usage and cost are recorded internally for observability.
- Timeouts and retry counts come from config.
- The port is provider-agnostic — switching to OpenAI direct, Anthropic, or an open-source model is a new adapter file, no use case changes.

---

## Port: `IFileStorage`

**Purpose:** Store and retrieve files — resumes in MVP, possibly generated JD HTML pages and other assets later.

**Behaviors:**
- `store(file, key)` — save a file at a logical key, return a storage reference.
- `retrieve(reference)` — return file bytes.
- `delete(reference)` — remove a file.
- `signed_url(reference, expiry)` — return a time-limited URL for direct browser download (optional; backends that don't support it raise `NotSupportedError`).

**Contract notes:**
- MVP implementation writes to **local disk**.
- Post-MVP implementation is **Azure Blob Storage** — another file under `infrastructure/storage/azure_blob/` implementing the same port. No use case changes.
- The reference is opaque — callers don't construct paths themselves.
- Returned references must be stable across backends so we can migrate stored files without breaking links.

---

## Port: `IResumeParser`

**Purpose:** Extract text content from resume files (PDF, DOCX).

**Behaviors:**
- `extract_text(file_bytes, mime_type)` — return plain text; raise on unsupported types.

**Contract notes:**
- A simple library-backed implementation in MVP. Replaceable with an AI-powered parser later.

---

## Port: `IEventBus`

**Purpose:** Publish and subscribe to domain events.

**Behaviors:**
- `publish(event)` — emit an event.
- `subscribe(event_type, handler)` — register a handler (typically done at startup).

**Contract notes:**
- MVP implementation is in-process (synchronous or via FastAPI BackgroundTasks).
- Future implementations use Kafka/RabbitMQ.
- The contract is the same — use cases don't know which is wired in.

---

## Port: `IClock`

**Purpose:** Get the current time. Yes, even time is behind a port.

**Behaviors:**
- `now()` — return the current UTC datetime.

**Contract notes:**
- Why this matters: tests need to control time. Domain code never calls `datetime.now()` directly.

---

## Port: `IIdGenerator`

**Purpose:** Generate stable unique IDs for entities.

**Behaviors:**
- `new_id()` — return a new unique ID (UUID v7 in MVP for sort-friendly behavior).

**Contract notes:**
- Allows tests to inject predictable IDs.
- Implementations can swap UUID generators or use external ID services.

---

## Result Types Used By Ports

Ports return small, immutable result objects, never tuples or dicts.

**`PortalPostingResult`**
- `portal_name`
- `status` (success | failure)
- `public_url` (on success)
- `external_id` (the ID the portal assigned, if any)
- `failure_reason` (on failure)

**`DeliveryResult`**
- `channel_name`
- `status`
- `external_id`
- `failure_reason`

**`BroadcastResult`**
- Same shape as `DeliveryResult`.

These live in `src/application/dto/` alongside the use case input/output DTOs.

---

## Adapter Registration Pattern

Every adapter family follows the same pattern in `infrastructure/<family>/registry.py`:

1. Read the relevant config (`config/portals.yaml`, `config/channels.yaml`).
2. For each enabled entry, look up the adapter class by name.
3. Instantiate it with its config.
4. Return a registry mapping name → adapter instance.

The DI container wires this registry into the use cases that need it. A use case that needs to post to all portals receives the registry and iterates; one that targets a specific portal looks it up by name.

---

## Adding a New Capability

Adding a new portal/channel/LLM is the same recipe every time:

1. **Don't change the port.** If the existing port can't express what you need, the port is wrong — fix the port (carefully, all adapters need updating) before adding anything.
2. **Add a new file** in the relevant `infrastructure/<family>/` folder, implementing the port.
3. **Register the adapter** by adding it to the registry's lookup table.
4. **Enable it in config** when ready to use.
5. **Write a contract test** in `tests/contract/` that exercises the new adapter against a recorded or live external service.

No use case, no domain code, no other adapter is touched. That's the whole architectural promise made concrete.
