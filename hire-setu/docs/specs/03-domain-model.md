# Domain Model

This document defines the business concepts at the heart of HireSetu. These models live in `src/domain/` and are pure — they have no knowledge of databases, APIs, frameworks, or any external system.

The domain captures *what is true about the business of hiring*, independent of how we store, transport, or present it.

---

## Bounded Contexts

The domain is split into seven bounded contexts. Each owns one cohesive area of meaning, with its own vocabulary and rules.

| Context | What it owns |
|---------|--------------|
| `requisition` | A hiring manager's request to fill a role, and its review by HR |
| `job` | A published job and its description |
| `candidate` | An applicant and their resume |
| `screening` | Scoring and shortlisting decisions |
| `pipeline` | Application state as it moves through hiring stages |
| `referral` | Employees referring candidates, and rewards owed |
| `shared` | Cross-context primitives (IDs, value objects used everywhere) |

---

## Shared Primitives

Used by multiple contexts. Defined once in `domain/shared/`.

### Value Objects

**`CollarType`**
An enum: `WHITE` or `BLUE`. Drives downstream routing (which channel notifies the candidate, which portal gets emphasis). Captured at requisition time and again at application time.

**`ContactInfo`**
A small bundle of contact details. May contain email, phone, telegram handle. At least one must be present.

**`EmploymentType`**
An enum: `FULL_TIME`, `PART_TIME`, `CONTRACT`, `INTERNSHIP`.

**`Urgency`**
An enum: `NORMAL`, `URGENT`. Affects how soon notifications go out and how candidates are surfaced.

**`Location`**
A simple value object: city and country at minimum. Remote-friendly flag optional.

**`MoneyRange`**
A min and max value in a given currency. Used for budgets and salary ranges. Validates min ≤ max.

**`Skill`**
A named skill (e.g., `Skill("Python")`). String comparisons are case-insensitive.

**`Department`**
A value object representing an organizational unit. Used for routing requisitions, matching referrers, and grouping employees.

### IDs

Every entity has a stable, system-generated ID. IDs are opaque — never inferred from business data. They are value objects, not raw strings, so the type system catches mixing them up.

- `RequisitionId`
- `JobId`
- `CandidateId`
- `ApplicationId`
- `EmployeeId`
- `ReferralId`

---

## Context: Requisition

The starting point of every hire. Owns the full lifecycle of the request, including HR's review.

### Entities

**`Requisition`**
A hiring manager's request to fill one or more positions. Captures everything needed to write a job description: role, collar type, location, experience, skills, headcount, budget, urgency, free-form notes.

Holds a status that follows this lifecycle:

```
DRAFT
  │ submit
  ▼
SUBMITTED
  │ (HR picks up)
  ▼
HR_REVIEWING
  │
  ├─ reject_by_hr(reason) ──→ REJECTED_BY_HR  ──┐
  │                                              │ revise()
  │                                              ▼
  │                                            SUBMITTED  (loops back)
  │
  └─ approve_by_hr() ──→ APPROVED
                          │ publish (after JD approval)
                          ▼
                        PUBLISHED
                          │ close
                          ▼
                        CLOSED
```

A rejected requisition can be revised and resubmitted any number of times — each cycle adds an entry to its review history.

**`HiringManager`**
The person who raised the requisition. Identified by their Telegram handle in MVP. Holds department membership.

**`HRReviewer`**
The HR person who reviews requisitions. In MVP this is a single hardcoded identity, but it's modeled as a distinct entity so multi-HR support is a data change, not a code change.

### Value Objects

**`ReviewDecision`**
Captures one HR review action: who reviewed, when, the decision (`APPROVED` or `REJECTED`), and a reason text (mandatory for rejection). A requisition holds an ordered list of these for its full review history.

### Domain Rules

- A requisition needs a role title, collar type, location, and at least one skill before it can be submitted.
- Only a `SUBMITTED` requisition can transition to `HR_REVIEWING`.
- Only `HR_REVIEWING` can transition to `APPROVED` or `REJECTED_BY_HR`.
- Rejection requires a non-empty reason string.
- Only `REJECTED_BY_HR` can transition back to `SUBMITTED` (via revise).
- Only `APPROVED` requisitions can be published.
- Once `PUBLISHED`, role and collar type are frozen.
- Headcount must be at least one.

### Events Emitted

- `RequisitionRaised` — when status moves to `SUBMITTED` (first time or after revise)
- `RequisitionPickedUpByHR` — when HR starts reviewing
- `RequisitionApprovedByHR` — HR approved
- `RequisitionRejectedByHR` — HR rejected (event carries the reason)
- `RequisitionRevised` — hiring manager revised and resubmitted
- `RequisitionPublished` — went live
- `RequisitionClosed` — hiring complete or abandoned

---

## Context: Job

The job description and its publication state. HR's JD review lives here.

### Entities

**`Job`**
A published instance of a requisition. Owns its job description, the portal posting state, and the link back to the requisition. A requisition can only have one active job at a time.

Holds a status:

```
DRAFT
  │ AI generates JD
  ▼
JD_READY_FOR_HR_REVIEW
  │
  ├─ regenerate(instructions) ──→ DRAFT  (loops)
  │
  └─ approve_jd_by_hr() ──→ JD_APPROVED
                              │ publish
                              ▼
                            PUBLISHED
                              │ close
                              ▼
                            CLOSED

(separate failure state)
  JD_GENERATION_FAILED  — terminal until manual recovery
```

**`JobDescription`**
The textual content shown to candidates. Has versioned fields: summary, responsibilities, requirements, nice-to-haves, benefits. Generated by AI initially, but each HR edit produces a new version. The active description is always the highest version.

### Domain Rules

- A `Job` is created only from an `APPROVED` requisition.
- A `JobDescription` must have a non-empty summary and at least one requirement.
- A job cannot be published until HR has approved the active JD version.
- Once a job is published, the JD is locked. Further edits create new versions but the published page reflects the version active at publish time.
- A job carries a public slug derived from the role title — used for the public URL.

### Events Emitted

- `JobDescriptionGenerated` — AI produced a draft (status → JD_READY_FOR_HR_REVIEW)
- `JobDescriptionApprovedByHR` — HR approved
- `JobDescriptionRegenerationRequested` — HR asked for another draft
- `JobPublished` — went live on portals/channels (and triggers referral alerts)
- `JobUnpublished` — taken down

---

## Context: Candidate

People who apply to jobs.

### Entities

**`Candidate`**
A person who has applied to at least one job. Holds name, contact info, declared collar type, and a reference to their resume.

**`Resume`**
The candidate's resume file plus extracted text (extraction is an infrastructure concern; the domain just holds the result).

**`Application`**
A specific candidate's application to a specific job. This is the entity that moves through the pipeline. Optionally carries a `ReferralId` if the candidate came in through a referrer's link or named one on the form.

### Domain Rules

- A candidate has at least one contact method (email, phone, or telegram).
- A candidate's preferred notification channel is derived from their collar type — but is overridable per application.
- One candidate may have many applications, but only one active application per job.

### Events Emitted

- `CandidateApplied` — new application created (event carries optional referral reference)
- `CandidateContactUpdated` — contact info changed

---

## Context: Screening

The decision-support layer for whether a candidate moves forward.

### Entities

**`ScreeningResult`**
The output of running an application through screening. Holds a score (0–100), a short rationale, and the timestamp. Tied to a specific application.

### Value Objects

**`Score`**
An integer from 0 to 100. Validated on construction.

**`ScoreBand`**
Derived from a score: `STRONG` (≥80), `MAYBE` (50–79), `WEAK` (<50). Thresholds are configurable, not hardcoded.

### Domain Rules

- A `ScreeningResult` is immutable once recorded — re-screening creates a new result, doesn't mutate the old one.
- A score must be paired with a rationale.

### Events Emitted

- `ApplicationScreened` — screening completed

---

## Context: Pipeline

The ATS state machine — where an application is in the hiring process.

### Entities

**`PipelineStage`**
An enum with strict transitions: `APPLIED → SCREENED → SHORTLISTED → INTERVIEWING → OFFERED → HIRED`. Plus terminal states `REJECTED` and `WITHDRAWN`.

The transitions allowed are defined explicitly — arbitrary state jumps raise a domain exception.

### Domain Rules

- New applications start in `APPLIED`.
- An application reaches `SCREENED` only after a `ScreeningResult` is recorded.
- `REJECTED` and `WITHDRAWN` are terminal.
- A reason is required when transitioning to `REJECTED`.

### Events Emitted

- `ApplicationAdvanced` — moved forward in the pipeline
- `ApplicationRejected` — moved to rejected
- `ApplicationHired` — reached HIRED (special event because it triggers referrer reward)
- `ApplicationWithdrawn` — candidate withdrew

---

## Context: Referral

Existing employees referring candidates for open roles. Now in MVP.

### Entities

**`Employee`**
An existing employee of the company, eligible to refer candidates. Holds name, contact info (email, telegram handle), department, role/title, skills/tags. Imported from CSV in MVP; sourced from HRIS later.

**`ReferralInvitation`**
When a job is published, the system computes the set of eligible employees and creates one `ReferralInvitation` per (employee, job) pair. Each invitation carries:
- A unique shareable link (token-based)
- Sent timestamp, channel used
- Status: `SENT`, `LINK_OPENED`, `REFERRED_AT_LEAST_ONE`

**`Referral`**
The relationship between a referrer (employee) and a candidate (their application). Created when:
- A candidate applies via the referrer's shareable link, OR
- A candidate enters the referrer's name/handle in the "Referred by" field manually

Holds the referrer, the application, the source (link vs. manual), and the reward state.

**`Reward`**
Owed to a referrer when their referral reaches `HIRED`. Holds amount (from policy), status (`OWED`, `MARKED_PAID` — payment processing itself is out of MVP), and the linked referral.

### Value Objects

**`ReferralPolicy`**
The rules for who is eligible to refer for a job, and what reward amount applies. In MVP, the policy is configurable and supports:
- Department match (same department gets first alert)
- Skill overlap threshold
- Role-family tags
- Reward amount (flat or per-collar-type)

Lives in config, not as a domain value object's data — the domain has a `ReferralPolicy` interface that the config-backed implementation satisfies.

### Domain Rules

- An `Employee` must have at least one contact method.
- A `ReferralInvitation` is only created from an `APPROVED` (and now publishing) `Job`.
- The same employee gets at most one invitation per job.
- A `Referral` is uniquely keyed by (employee, application) — a candidate can only be "referred by" one employee per application.
- A `Reward` is created only when the referral's application reaches `HIRED`.
- A referrer cannot refer themselves (employee email/handle matched against application).

### Events Emitted

- `ReferralInvitationSent` — employee was notified about a new opportunity
- `CandidateReferred` — a referral was created (application linked to an employee)
- `ReferralResultedInHire` — referrer's candidate was hired; reward is owed
- `RewardMarkedPaid` — finance side marked the reward as paid (manual in MVP)

---

## Cross-Context Communication

Bounded contexts don't reach into each other's internals. They communicate through:

1. **Domain events** — e.g., `RequisitionApprovedByHR` triggers JD generation; `JobPublished` triggers both portal posting and referral invitation creation.
2. **IDs** — a `Job` holds a `RequisitionId`, an `Application` may hold a `ReferralId`, etc.
3. **Shared primitives** — `CollarType`, `ContactInfo`, `Department` live in `domain/shared/`.

This keeps each context independently understandable.

---

## What the Domain Does NOT Contain

- No database models, no ORM classes
- No HTTP request/response shapes
- No JSON serialization
- No Telegram, Resend, Microsoft Foundry, or Google for Jobs references
- No `async`/`await` (the domain is sync; orchestration is async at the use-case layer)
- No logging — domain methods raise exceptions or return values, they don't log

If any of these creep into `domain/`, the design is wrong.

---

## Why This Matters

The domain is the only part of HireSetu that's safe from churn. APIs change, portals come and go, databases get swapped — but `Requisition`, `Application`, `PipelineStage`, `Referral` describe hiring itself, and hiring isn't changing. Build everything else around this stable core.
