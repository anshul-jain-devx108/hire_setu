# The HireSetu Architecture Explained

This is **Hexagonal Architecture** (a.k.a. Ports & Adapters) combined with **Domain-Driven Design**. The whole idea can be summarized in one sentence:

> **Business logic sits in the center and knows nothing about the outside world. Everything external — databases, portals, WhatsApp, APIs — plugs in from the edges.**

Let me walk you through it layer by layer.

---

## The Mental Model: Concentric Circles

Picture your code as four rings, with strict rules about which ring can talk to which:

```
       ┌─────────────────────────────────────────┐
       │  interfaces/  ← REST API, webhooks,     │   OUTSIDE WORLD comes IN
       │                workers, CLI             │
       │   ┌─────────────────────────────────┐   │
       │   │  application/  ← use cases,     │   │   ORCHESTRATION
       │   │                  ports          │   │
       │   │   ┌─────────────────────────┐   │   │
       │   │   │                         │   │   │
       │   │   │      domain/            │   │   │   PURE BUSINESS RULES
       │   │   │   (the business)        │   │   │   (no I/O, no frameworks)
       │   │   │                         │   │   │
       │   │   └─────────────────────────┘   │   │
       │   └─────────────────────────────────┘   │
       │  infrastructure/ ← DB, Naukri, Twilio,  │   OUTSIDE WORLD goes OUT
       │                    LLMs, Redis          │
       └─────────────────────────────────────────┘

       The Dependency Rule: arrows ALWAYS point INWARD.
       Outer rings know about inner rings. Inner rings know nothing about outer rings.
```

---

## Layer 1: `domain/` — The Heart

This is **pure business logic**. It models the real-world concepts of recruitment.

### Bounded Contexts (sub-folders)
Each sub-folder is a **bounded context** — an isolated chunk of the business with its own vocabulary:

| Context | What it models |
|---------|----------------|
| `requisition/` | A hiring manager raised a request for a role |
| `job/` | The job itself and its description (JD) |
| `candidate/` | An applicant, their resume, contact info, white/blue collar type |
| `screening/` | Scoring and shortlisting logic |
| `referral/` | Employee referrals, referrers, rewards |
| `pipeline/` | The ATS state machine (applied → screened → interviewed → hired) |
| `shared/` | Common primitives used across contexts |

### What lives inside each context
- **`entities.py`** — Objects with identity (a `Candidate` has an ID; two candidates with the same name are still different)
- **`value_objects.py`** — Objects defined by their values (a `Skill("Python")` is interchangeable with any other `Skill("Python")`)
- **`events.py`** — Things that happened (`RequisitionRaised`, `CandidateShortlisted`)
- **`repository.py`** — **Abstract interface** for persistence. The domain says *"I need to save a Candidate somewhere"* but doesn't care if it's Postgres or MongoDB.

**Critical rule:** Nothing in `domain/` imports from `infrastructure/`, `interfaces/`, or any framework. You should be able to run all domain tests with zero mocks, zero database, in milliseconds.

---

## Layer 2: `application/` — The Conductor

This layer **orchestrates** the domain to achieve real user goals.

### `use_cases/`
Each file is **one user-facing operation**:
- `raise_requisition.py` — "Hiring manager submits a new request"
- `generate_jd.py` — "Auto-generate a JD from the requisition"
- `post_job_to_portals.py` — "Publish the job to all configured portals"
- `screen_resume.py` — "Score this resume against this JD"
- `notify_candidate.py` — "Send a message — route by collar type"

A use case typically: receives input → calls domain logic → calls ports → returns output. It's the **only place orchestration logic lives**.

### `ports/` — The Critical Concept
These are **abstract interfaces** that the application layer needs but doesn't implement:

```python
# application/ports/portal_port.py (conceptual)
class IJobPortalAdapter(ABC):
    @abstractmethod
    def post_job(self, job: Job) -> PortalPostingResult: ...
```

The use case says *"give me something that can post a job"*. It doesn't know or care if it's Naukri, LinkedIn, or a future portal that doesn't exist yet. **This is what makes the system adaptive.**

---

## Layer 3: `infrastructure/` — The Outside World (Outbound)

This is where **all messy I/O lives**. Each folder is a family of adapters that **implements** a port from the application layer.

### `portals/` — Adding a new portal = one file
- `base.py` — Defines the contract every portal must follow
- `naukri.py`, `linkedin.py`, `indeed.py`, `apna.py`, `workindia.py` — Each is one file that knows how to talk to that specific portal's API
- `registry.py` — A plugin loader. Reads `config/portals.yaml`, instantiates only the active ones

**Want to add Foundit tomorrow?** Drop in `foundit.py`, add it to the YAML, done. Zero changes to domain or use cases.

### `channels/` — Same pattern for messaging
- `whatsapp.py`, `sms.py`, `email.py`, `voice.py`
- Each implements the same `IMessagingChannel` port
- This is how you solve the **blue-collar problem from the PDF** — `notify_candidate` use case picks the channel based on `candidate.collar_type`, but the use case itself only knows about the abstract interface

### `llm/` — AI providers are also swappable
- `anthropic_client.py`, `openai_client.py` — Both implement `ILLMProvider`
- `prompts/` — Versioned prompt templates for JD generation, resume parsing, etc.
- Switch from Claude to GPT by changing one line in the DI container

### `persistence/`
- `sqlalchemy/` — Concrete implementations of the domain's abstract repositories
- The domain says `CandidateRepository.save(candidate)`; this folder is where SQL actually happens

### `messaging/`, `cache/`, `storage/`
- Event bus (Kafka/Redis), Redis cache, S3/GCS for resume files

---

## Layer 4: `interfaces/` — The Outside World (Inbound)

How does work *enter* the system? Through this layer.

| Folder | Purpose |
|--------|---------|
| `api/v1/` | REST endpoints (FastAPI) — hiring managers, recruiters, web/mobile UIs call these |
| `webhooks/` | WhatsApp messages arriving, portal callbacks ("a candidate applied on Naukri") |
| `workers/` | Background jobs — JD generation, resume screening, portal posting run async |
| `cli/` | Admin/ops commands |

**Why split sync from async?** Posting to 5 portals takes 30 seconds. You don't make the hiring manager wait. The API returns immediately, a worker handles the slow part. This is **how you scale**.

---

## `core/` — Cross-Cutting Concerns

Things every layer needs:
- `di.py` — **The dependency injection container**. This is the "wiring diagram" — when something asks for `IJobPortalAdapter`, the container returns the right concrete implementation based on config.
- `logging.py`, `security.py`, `observability.py`, `errors.py`

---

## `config/` — Configuration as Data

- `settings.py` — Pydantic settings, all env-driven (12-factor app principle)
- `portals.yaml` — `naukri: enabled: true, api_key: ...` — turn portals on/off without touching code
- `channels.yaml` — Same for WhatsApp/SMS/Email providers

**This is the "adaptive" part.** Behavior changes via config, not code.

---

## How a Single Request Flows Through the System

Let's trace **"Hiring manager raises a requisition via WhatsApp"**:

```
1. WhatsApp message arrives
       ↓
2. interfaces/webhooks/whatsapp.py  ← parses the message
       ↓
3. application/use_cases/raise_requisition.py  ← orchestrates
       ↓
4. domain/requisition/entities.py  ← creates a Requisition entity
       ↓                            ← validates business rules
5. application/ports/...  ← asks for a repository and event bus
       ↓                   (uses abstract interfaces only)
6. infrastructure/persistence/...  ← actually saves to Postgres
   infrastructure/messaging/...    ← publishes RequisitionRaised event
       ↓
7. interfaces/workers/jd_generation.py  ← wakes up on the event
       ↓
8. application/use_cases/generate_jd.py
       ↓
9. infrastructure/llm/anthropic_client.py  ← calls Claude
       ↓
10. RequisitionApproved event → triggers post_job_to_portals worker
       ↓
11. All active portals in config/portals.yaml get the job, in parallel
```

Notice the inner layers (steps 3, 4, 8) **never know** that step 1 was WhatsApp or step 9 was Claude. Tomorrow you swap WhatsApp for Telegram and Claude for GPT — steps 3, 4, 8 don't change.

---

## Why This Architecture Delivers Your Goals

| Your Goal | How the Architecture Achieves It |
|-----------|----------------------------------|
| **Configurable** | `config/*.yaml` toggles portals/channels at runtime; registry loads only what's enabled |
| **Maintainable** | Each bounded context owns one concept; domain tests run with no I/O |
| **Adaptive** | New portal/channel/LLM = new adapter file behind an existing port — no ripple effect |
| **Scalable** | Sync API stays fast; slow work runs in workers; event-driven boundaries between contexts |
| **Decoupled** | Domain has zero imports from infrastructure; layers only depend inward |
| **SOLID** | S: contexts have one reason to change · O: extend by adding adapters · L: all portals substitutable · I: separate ports per concern · D: domain depends on abstractions |

---

## The Tests Mirror The Layers

| Test type | What it covers | Speed |
|-----------|----------------|-------|
| `tests/unit/` | Pure domain + use cases (with fake ports) | Milliseconds |
| `tests/integration/` | Real adapters against test DB/services | Seconds |
| `tests/contract/` | Each portal adapter against a recorded API spec | Seconds |
| `tests/e2e/` | Full request flow through the API | Slower |

Fast tests run on every save; slow tests run in CI. Domain bugs caught in seconds, not minutes.

---

## The One Rule To Remember

> **The domain knows nothing about the outside world. Everything else exists to serve the domain.**

If you ever find yourself importing `requests`, `sqlalchemy`, or `twilio` inside `domain/`, you've broken the architecture. That's the only rule you need to police — everything else follows from it.
