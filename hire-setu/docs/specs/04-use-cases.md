# Use Cases

A use case is one user-facing operation. It orchestrates the domain to achieve a goal, using ports for everything external. Use cases live in `src/application/use_cases/`, one per file.

Each use case is specified by:
- **Trigger** — what causes it to run
- **Input** — what it needs
- **Steps** — what it does, in order
- **Output** — what it returns
- **Ports used** — abstractions it depends on
- **Events emitted** — domain events it publishes
- **Failure modes** — what can go wrong and how it's surfaced

---

## 1. Raise Requisition

**File:** `application/use_cases/raise_requisition.py`

**Trigger:** Hiring manager completes the Telegram intake flow.

**Input:** All requisition fields plus the hiring manager's identity.

**Steps:**
1. Validate input completeness using domain rules.
2. Construct a `Requisition` entity in `SUBMITTED` state.
3. Persist via the requisition repository.
4. Publish `RequisitionRaised` event.

**Output:** The new `RequisitionId`.

**Ports used:** `IRequisitionRepository`, `IEventBus`.

**Events emitted:** `RequisitionRaised` (subscriber notifies HR that a new requisition is pending review).

**Failure modes:**
- Missing required field → `InvalidRequisitionError`
- Persistence failure → propagates

---

## 2. Revise Rejected Requisition

**File:** `application/use_cases/revise_requisition.py`

**Trigger:** Hiring manager runs `/revise` on Telegram after HR rejection.

**Input:** `RequisitionId`, updated fields.

**Steps:**
1. Load the requisition.
2. Confirm status is `REJECTED_BY_HR`.
3. Apply the field updates via domain methods (which validate).
4. Transition back to `SUBMITTED` via `revise()` domain method.
5. Persist.
6. Publish `RequisitionRevised` event (subscriber notifies HR).

**Output:** Updated requisition.

**Ports used:** `IRequisitionRepository`, `IEventBus`.

**Events emitted:** `RequisitionRevised`, `RequisitionRaised` (re-emitted so HR queue picks it up).

**Failure modes:**
- Not in rejected state → `IllegalStateTransitionError`

---

## 3. HR Reviews Requisition (Approve)

**File:** `application/use_cases/approve_requisition.py`

**Trigger:** HR clicks "Approve" on the dashboard's review queue.

**Input:** `RequisitionId`, approving HR reviewer identity.

**Steps:**
1. Load the requisition.
2. Apply the `approve_by_hr(reviewer)` domain method (which enforces state transition and records the review decision).
3. Persist.
4. Publish `RequisitionApprovedByHR` event — this triggers JD generation downstream and notifies the hiring manager.

**Output:** Updated requisition.

**Ports used:** `IRequisitionRepository`, `IEventBus`.

**Events emitted:** `RequisitionApprovedByHR`.

**Failure modes:**
- Requisition not in `SUBMITTED` or `HR_REVIEWING` state → `IllegalStateTransitionError`

---

## 4. HR Reviews Requisition (Reject)

**File:** `application/use_cases/reject_requisition.py`

**Trigger:** HR clicks "Reject" on the dashboard and provides a reason.

**Input:** `RequisitionId`, HR reviewer identity, rejection reason (mandatory, non-empty).

**Steps:**
1. Validate the reason is non-empty (use case-level guard; domain enforces too).
2. Load the requisition.
3. Apply `reject_by_hr(reviewer, reason)` domain method.
4. Persist.
5. Publish `RequisitionRejectedByHR` event — subscriber notifies the hiring manager on Telegram with the reason and a `/revise` prompt.

**Output:** Updated requisition.

**Ports used:** `IRequisitionRepository`, `IEventBus`.

**Events emitted:** `RequisitionRejectedByHR` (event payload includes the reason).

**Failure modes:**
- Empty reason → `ValidationError`
- Wrong state → `IllegalStateTransitionError`

---

## 5. Generate Job Description

**File:** `application/use_cases/generate_jd.py`

**Trigger:** Subscriber on `RequisitionApprovedByHR` event.

**Input:** `RequisitionId`.

**Steps:**
1. Load the requisition.
2. Build the LLM prompt from the requisition fields using the prompt template.
3. Call the LLM port (Microsoft Foundry behind `ILLMProvider`) to generate the JD.
4. Validate the output against the structured `JobDescription` schema.
5. Construct a `Job` entity in `JD_READY_FOR_HR_REVIEW` state, attach the description.
6. Persist the job.
7. Publish `JobDescriptionGenerated` event — subscriber notifies HR that the JD is ready for review.

**Output:** The new `JobId`.

**Ports used:** `IRequisitionRepository`, `IJobRepository`, `ILLMProvider`, `IEventBus`.

**Events emitted:** `JobDescriptionGenerated`.

**Failure modes:**
- LLM returns malformed output → retry per config; on exhaustion, mark job `JD_GENERATION_FAILED` and notify HR
- LLM unavailable → same as above

---

## 6. HR Reviews JD (Approve)

**File:** `application/use_cases/approve_jd.py`

**Trigger:** HR clicks "Approve JD" on the dashboard, possibly after editing.

**Input:** `JobId`, optionally edited JD fields, HR reviewer identity.

**Steps:**
1. Load the job.
2. If HR provided edits, create a new `JobDescription` version with `generated_by = human`.
3. Apply `approve_description_by_hr(reviewer)` domain method.
4. Persist.
5. Publish `JobDescriptionApprovedByHR` event.

**Output:** Updated job.

**Ports used:** `IJobRepository`, `IEventBus`.

**Events emitted:** `JobDescriptionApprovedByHR`.

---

## 7. Regenerate JD

**File:** `application/use_cases/regenerate_jd.py`

**Trigger:** HR clicks "Regenerate" with optional instructions.

**Input:** `JobId`, optional regeneration instructions string.

**Steps:**
1. Load the job.
2. Apply `request_regeneration()` domain method (transitions back to `DRAFT`).
3. Call the LLM port with the original requisition fields + HR's instructions appended.
4. Validate output.
5. Append a new `JobDescription` version (incrementing version).
6. Transition back to `JD_READY_FOR_HR_REVIEW`.
7. Persist.
8. Publish `JobDescriptionGenerated` event.

**Output:** The new JD version.

**Ports used:** `IJobRepository`, `IRequisitionRepository`, `ILLMProvider`, `IEventBus`.

---

## 8. Publish Job

**File:** `application/use_cases/publish_job.py`

**Trigger:** HR clicks "Publish" on the dashboard.

**Input:** `JobId`.

**Steps:**
1. Load the job. Confirm JD is approved.
2. Apply `publish()` domain method, transitioning to `PUBLISHED`.
3. Persist.
4. Publish `JobPublished` event.
5. Subscribers fan out to: (a) all enabled portal adapters, (b) the broadcast channel, (c) referral invitation generator — each runs as a background task.

**Output:** Public URL of the job page.

**Ports used:** `IJobRepository`, `IEventBus`.

**Events emitted:** `JobPublished`.

---

## 9. Post to Portal (per portal, background)

**File:** `application/use_cases/post_to_portal.py`

**Trigger:** Subscriber on `JobPublished` — one task per enabled portal.

**Input:** `JobId`, portal name.

**Steps:**
1. Load the job and its description.
2. Resolve the portal adapter from the registry.
3. Call `adapter.post_job(job)`.
4. Record the result.
5. Publish `JobPostedToPortal` or `JobPortalPostingFailed`.

**Ports used:** `IJobRepository`, `IJobPortalAdapter`.

---

## 10. Broadcast Job

**File:** `application/use_cases/broadcast_job.py`

**Trigger:** Subscriber on `JobPublished`.

**Input:** `JobId`.

**Steps:**
1. Load the job.
2. Render the broadcast template with job details.
3. Send via the broadcast channel adapter (Telegram public channel in MVP).
4. Record the broadcast result.

**Ports used:** `IJobRepository`, `IBroadcastChannel`.

---

## 11. Create Referral Invitations

**File:** `application/use_cases/create_referral_invitations.py`

**Trigger:** Subscriber on `JobPublished`.

**Input:** `JobId`.

**Steps:**
1. Load the job.
2. Use `IReferralPolicy` to compute the set of eligible employees (department match, skills overlap, role-family tags).
3. For each eligible employee, create a `ReferralInvitation` with a unique shareable token.
4. Persist invitations.
5. For each invitation, publish `ReferralInvitationCreated` event.

**Output:** Count of invitations created.

**Ports used:** `IJobRepository`, `IEmployeeDirectory`, `IReferralPolicy`, `IReferralInvitationRepository`, `IEventBus`.

**Events emitted:** `ReferralInvitationCreated` (per invitation).

---

## 12. Send Referral Invitation

**File:** `application/use_cases/send_referral_invitation.py`

**Trigger:** Subscriber on `ReferralInvitationCreated`.

**Input:** `ReferralInvitationId`.

**Steps:**
1. Load the invitation, employee, and job.
2. Render the invitation template.
3. Send via the appropriate channel — Telegram DM first if the employee has a Telegram handle, email otherwise.
4. Mark the invitation as `SENT` with timestamp and channel.
5. Publish `ReferralInvitationSent`.

**Ports used:** `IReferralInvitationRepository`, `IEmployeeDirectory`, `IJobRepository`, `IMessagingChannel`.

---

## 13. Submit Application

**File:** `application/use_cases/submit_application.py`

**Trigger:** Candidate submits the public application form.

**Input:** `JobId`, candidate name, contact info, resume file, self-declared collar type, optional referral token (from URL) or referrer name (from form field).

**Steps:**
1. Validate the job is open for applications.
2. Persist the resume file via the storage port; extract text.
3. Find-or-create the `Candidate`.
4. If a referral token is present and valid, link the `Application` to the referring employee (creates a `Referral`).
5. Else if a referrer name was entered manually, attempt to match it to an `Employee`; if matched, create a `Referral` with source `MANUAL`.
6. Create an `Application` for this candidate against this job.
7. Persist.
8. Publish `CandidateApplied` event (with optional `ReferralId`).
9. If referral was created, publish `CandidateReferred` event.

**Output:** `ApplicationId`.

**Ports used:** `IJobRepository`, `ICandidateRepository`, `IApplicationRepository`, `IReferralRepository`, `IEmployeeDirectory`, `IFileStorage`, `IResumeParser`, `IEventBus`.

**Events emitted:** `CandidateApplied`, optionally `CandidateReferred`.

---

## 14. Notify Referrer of Application

**File:** `application/use_cases/notify_referrer_of_application.py`

**Trigger:** Subscriber on `CandidateReferred`.

**Input:** `ReferralId`.

**Steps:**
1. Load the referral, the referring employee, and the candidate.
2. Render the "your referral applied" template.
3. Send via the referrer's preferred channel.
4. Record the notification.

**Ports used:** `IReferralRepository`, `IEmployeeDirectory`, `IMessagingChannel`.

---

## 15. Screen Application

**File:** `application/use_cases/screen_application.py`

**Trigger:** Subscriber on `CandidateApplied` event.

**Input:** `ApplicationId`.

**Steps:**
1. Load the application, candidate, job, and JD.
2. Build the screening prompt from JD + resume text.
3. Call the LLM port (Microsoft Foundry).
4. Validate output.
5. Construct a `ScreeningResult` entity.
6. Persist.
7. Advance the application's pipeline stage to `SCREENED`.
8. Publish `ApplicationScreened` event.

**Ports used:** `IApplicationRepository`, `IJobRepository`, `ILLMProvider`, `IScreeningResultRepository`, `IEventBus`.

---

## 16. Advance Application

**File:** `application/use_cases/advance_application.py`

**Trigger:** HR action on the dashboard (Shortlist, Move to Interview, Offer, Hire, Reject).

**Input:** `ApplicationId`, target stage, optional reason (required for rejection).

**Steps:**
1. Load the application.
2. Apply the pipeline transition via the domain state machine.
3. Persist.
4. Publish `ApplicationAdvanced`, `ApplicationRejected`, or `ApplicationHired`.

**Ports used:** `IApplicationRepository`, `IEventBus`.

---

## 17. Notify Candidate

**File:** `application/use_cases/notify_candidate.py`

**Trigger:** Subscriber on pipeline transition events.

**Input:** `ApplicationId`, event type.

**Steps:**
1. Load the candidate.
2. Resolve the right channel adapter based on collar type.
3. Render the template.
4. Send via the channel adapter.
5. Record the notification result.

**Ports used:** `IApplicationRepository`, `ICandidateRepository`, `IMessagingChannel`.

---

## 18. Process Referral Hire

**File:** `application/use_cases/process_referral_hire.py`

**Trigger:** Subscriber on `ApplicationHired`.

**Input:** `ApplicationId`.

**Steps:**
1. Load the application.
2. If it has a linked `Referral`:
   a. Load the referral and referring employee.
   b. Compute reward amount via `IReferralPolicy`.
   c. Create a `Reward` entity in `OWED` status.
   d. Persist.
   e. Notify the referrer of the hire and the reward owed.
3. Publish `ReferralResultedInHire`.

**Ports used:** `IApplicationRepository`, `IReferralRepository`, `IRewardRepository`, `IReferralPolicy`, `IMessagingChannel`, `IEventBus`.

---

## Use Case Pattern

Every use case follows the same shape:

1. **Receive a typed input** (a dataclass — never a raw dict)
2. **Load domain state** through repositories
3. **Apply domain logic** by calling methods on entities
4. **Persist** through repositories
5. **Publish events** for downstream reactions
6. **Return a typed output**

A use case never:
- Imports a concrete adapter (`telegram`, `resend`, `foundry`) — only ports
- Contains business rules (those belong in the domain)
- Knows what HTTP, Telegram, or Microsoft Foundry looks like
- Logs deeply — it raises typed exceptions, the caller logs

This shape is what makes use cases testable in milliseconds with no mocks: swap real adapters for in-memory fakes and the logic exercises end-to-end.

---

## The Human-in-the-Loop Pattern

Three use cases have human gates: requisition approve/reject, JD approve/regenerate, candidate advance/reject. They all share the same shape:

- The system never auto-advances past these
- Each requires an authenticated HR (or designated approver) identity
- Each records who decided and when (audit trail)
- The reason field is mandatory when rejecting

Building HITL as a uniform pattern means future gates (e.g., budget approval, offer review) follow the same structure.
