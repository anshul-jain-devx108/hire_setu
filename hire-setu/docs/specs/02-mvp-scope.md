# MVP Scope

This document locks down what HireSetu does in its first version, and what it deliberately does not. Anything outside this list is a future concern — the architecture is ready for it, the code is not.

---

## What HireSetu MVP Does

A hiring manager from a department raises a requisition on Telegram. **HR reviews it** — either approves it (and the system proceeds) or rejects it with a written reason (which goes back to the hiring manager). On approval, the system generates a job description with AI. **HR reviews the JD** — approves or sends back for regeneration. Once the JD is approved, the system publishes the job to Google for Jobs, broadcasts it on a Telegram channel, **and alerts relevant existing employees who may want to refer candidates**. Applications (direct or via referral) flow in, the system screens resumes with AI, and presents a unified pipeline to HR. Candidates are notified by email (white-collar) or Telegram (blue-collar).

Human-in-the-loop is built in at every consequential step. AI accelerates; HR decides.

---

## The End-to-End MVP Flow

```
Hiring Manager (Department)
   │
   │  /new on Telegram bot
   ▼
Telegram Bot (intake)
   │
   │  conversation captures requisition fields
   ▼
Requisition saved (status: SUBMITTED)
   │
   │  HR is notified — pending review
   ▼
HR reviews requisition
   │
   ├─ rejects with reason ──→ Hiring Manager notified, can revise & resubmit
   │
   └─ approves
   ▼
AI generates JD (Microsoft Foundry)
   │
   │  HR is notified — JD ready for review
   ▼
HR reviews JD
   │
   ├─ requests regeneration (optional instructions) ──→ loops back
   │
   └─ approves JD
   ▼
HR clicks Publish
   │
   ├──→ Google for Jobs page (public)
   ├──→ Telegram public channel (broadcast)
   └──→ Referral System: alert eligible existing employees
                         "We have an opportunity — you can refer."
   │
   ▼
Candidates apply (direct application form OR via referrer's shareable link)
   │
   │  resume uploaded; referrer credited if applicable
   ▼
AI screens resumes (Microsoft Foundry)
   │
   │  scored, ranked, surfaced to HR
   ▼
Recruiter Dashboard (HR)
   │
   │  advance / reject / contact
   ▼
Candidate notified
   │
   ├──→ Email via Resend (white-collar)
   └──→ Telegram DM (blue-collar)
   │
   ▼
On hire — referrer notified (if referred), reward marked owed
```

---

## The Two Human-in-the-Loop Gates

These are the points where HR must explicitly approve before the system moves forward. Both happen in the **HR web portal**:

| Gate | What HR reviews | Possible outcomes |
|------|-----------------|-------------------|
| **Requisition Review** | The hiring manager's request — role, headcount, budget, urgency, justification | Approve → JD generation starts. Reject (with required reason) → returns to hiring manager, who can revise and resubmit. |
| **JD Review** | The AI-generated job description | Approve → publish becomes available. Regenerate (with optional instructions) → AI produces a new version. Edit inline → HR can fix wording directly. |

These gates are non-negotiable. The system never auto-publishes a JD that no human has seen. HR gets Telegram pings when something hits their queue, but the actual review and decision happens in the web portal.

---

## Locked-In Choices

| Layer | Component | Choice |
|-------|-----------|--------|
| **Hiring Manager interface** | How requisitions enter | Telegram Bot (conversational flow) |
| **HR interface** | Review, approve, manage pipeline | **Web Portal (Next.js dashboard)** |
| **Candidate interface** | Apply to jobs | Public web application form |
| **AI Provider** | JD generation, resume screening | **Microsoft Foundry (Azure AI Foundry)** |
| **Portal** | Job posting destination | Google for Jobs (schema.org JobPosting page) |
| **Channel — White-collar candidates** | Candidate email | Resend |
| **Channel — Blue-collar candidates** | Candidate broadcast & DM | Telegram (same bot, public channel + DM) |
| **Channel — Hiring Manager pings** | Status updates (approved/rejected/published) | Telegram DM (same bot) |
| **Channel — Referrer alerts** | Notifying existing employees | Telegram DM (and email fallback via Resend) |
| **Channel — HR alerts** | "New requisition pending review", SLA reminders | Telegram DM ping + persistent queue in the web portal |
| **Database (MVP)** | Relational store | SQLite (single file) |
| **Database (post-MVP target)** | Relational store | Microsoft SQL Server (swap is an adapter change, no domain change) |
| **File storage** | Resumes, generated assets | Local disk (MVP) → **Azure Blob Storage** (post-MVP) |
| **Async work** | Background jobs | FastAPI BackgroundTasks (in-process) |
| **API framework** | HTTP server | FastAPI |
| **Frontend stack** | Web portal | Next.js + Tailwind + shadcn/ui |
| **Deployment** | Hosting | Single VM or Railway/Render |

---

## In Scope — Features

### Requisition Intake
- Telegram bot with a conversational `/new` flow
- Captures: role title, collar type, department, location, employment type, experience required, key skills, headcount, budget (optional), urgency, notes
- Stores requisition with status `DRAFT → SUBMITTED → HR_REVIEWING → APPROVED | REJECTED → PUBLISHED → CLOSED`
- Hiring manager notified on every status change (approved, rejected with reason, published)

### HR Requisition Review (Human-in-the-Loop #1)
- HR sees all `SUBMITTED` requisitions in a dedicated "Pending Review" queue on the dashboard
- HR can approve, or reject with a mandatory written reason
- On rejection: hiring manager is notified via Telegram with the reason and a `/revise` action to resubmit
- A requisition can cycle through review multiple times

### Job Description Generation
- Triggered automatically after HR approves the requisition
- One Microsoft Foundry call with a versioned prompt template
- Output validated against a structured schema
- Status moves to `JD_READY_FOR_HR_REVIEW`

### HR JD Review (Human-in-the-Loop #2)
- HR sees the AI-generated JD in the dashboard
- Actions: approve, edit inline, request regeneration with optional instructions
- Regeneration creates a new version; old versions retained for audit
- JD never reaches a portal until HR approves

### Job Publishing
- "Publish" button enabled only after JD approval
- Generates a public job page with schema.org JobPosting markup (Google for Jobs)
- Posts an announcement to the configured Telegram public channel
- Triggers Referral System alerts
- All three run in parallel as background tasks

### Referral System
- Maintains a directory of existing employees (seed: imported from CSV in MVP)
- When a job is published, the system identifies eligible referrers based on configurable matching (department, skills overlap, role-family tags)
- Eligible employees receive a Telegram DM (with email fallback): "We're hiring a <role>. Refer someone — your referral link: <url>"
- Each referrer gets a unique shareable link that pre-fills the referrer on the application form
- The applicant's form has an optional "Referred by" field as a fallback for manual entry
- HR sees, per applicant, whether they were referred and by whom
- On hire, referrer is notified and reward is marked owed (payout itself is out of scope for MVP — tracked, not processed)

### Candidate Application
- Public application page (linked from Google for Jobs + Telegram + referral links)
- Captures: name, contact info (email + phone), resume file, collar type self-declaration, referrer (auto-filled or manual)
- Resume stored locally on disk (S3 later)

### Resume Screening
- Triggered automatically on application
- Microsoft Foundry reads the JD + resume, returns a score (0–100) and a short rationale
- Sorted into ranked buckets in the dashboard

### Recruiter Dashboard
- "Pending Review" queue (requisitions and JDs awaiting HR action)
- All active requisitions list
- Per requisition: pipeline stages, applicant list with scores, referrer info, filters
- Referrals view: list of referrers, their referred candidates, status, rewards owed
- Actions: approve/reject requisition, approve/regenerate/edit JD, publish, advance candidate, reject, send message

### Candidate Notifications
- Triggered by pipeline state transitions (e.g., shortlisted, rejected)
- White-collar candidates → Resend email
- Blue-collar candidates → Telegram DM
- Templates configurable per state

### Hiring Manager Notifications
- Requisition approved → "Your requisition is approved. JD is being drafted."
- Requisition rejected → "HR has sent the requisition back. Reason: <text>. /revise to resubmit."
- Job published → "Your role is live."
- Position filled → "Great news, the role is filled."

### Referrer Notifications
- Eligible to refer → "We're hiring a <role>. Refer using <link>."
- Their referral applied → "<Name> applied via your referral."
- Their referral was hired → "<Name> was hired — thanks! Reward owed."

---

## Out of Scope (Future)

| Area | Why deferred |
|------|--------------|
| WhatsApp integration | Meta approval flow + template review takes days; Telegram covers the demo |
| Naukri / LinkedIn / Indeed / Apna / WorkIndia | Paid APIs, partner agreements needed |
| Mobile app for hiring managers and HR | Telegram + web dashboard cover MVP |
| Referral reward payout/processing | Tracked in MVP; payment integration is its own project |
| Interview scheduling | Calendar integrations add scope; manual for now |
| Multi-tenant / multi-company | Single company in MVP |
| Authentication / RBAC | Hardcoded HR and demo manager identities; real auth later |
| SQL Server, Redis, Celery, Kafka | SQLite + BackgroundTasks is enough for MVP volume; SQL Server migration is a planned adapter swap |
| Azure Blob Storage for resumes | Local disk storage is fine for MVP; Blob is the post-MVP target |
| SMS, voice calls (IVR) | Telegram covers blue-collar reach |
| Analytics dashboards | Defer until real usage |
| Compliance features (DPDP, audit logs beyond domain events) | Add when first enterprise customer signs |
| Multi-language UI | English only |
| Alternative LLM providers (OpenAI, Anthropic direct, open-source) | Microsoft Foundry is enough for MVP — the port abstraction is ready for more |
| HRIS integration to auto-sync employees | Employees are CSV-imported in MVP |

---

## Architectural Promise

Every "Out of Scope" item above is something the architecture is **ready to receive without refactoring**. Adding Naukri means writing one new file in `infrastructure/portals/`. Adding WhatsApp means one file in `infrastructure/channels/`. Swapping SQLite for SQL Server means a new adapter under `infrastructure/persistence/`. Swapping local disk for Azure Blob means a new adapter under `infrastructure/storage/`. Adding an HRIS sync means one new adapter behind a new port.

The MVP is small. The shape is right for everything that comes next.

---

## What "Done" Looks Like

The MVP is complete when, in a single demo run, we can:

1. Open Telegram as a hiring manager, message the bot, complete the `/new` flow
2. See HR receive a Telegram ping AND see the requisition in the HR web portal's review queue
3. In the web portal as HR, reject once with a reason; see the hiring manager receive the rejection on Telegram, revise, resubmit
4. In the web portal as HR, approve the resubmitted requisition
5. See an AI-generated JD appear in the web portal for HR review
6. In the web portal as HR, edit one line, approve the JD
7. Click Publish in the web portal — see the Google for Jobs page go live, the Telegram channel get the broadcast, and three eligible employees receive a referral alert on Telegram
8. Open the public application page (one direct, one via a referral link), submit two resumes
9. See both applicants appear in the HR web portal with AI scores, the referred one tagged with the referrer's name
10. Click "Shortlist" on the top candidate in the web portal — see them receive the email/Telegram DM
11. Mark them "Hired" in the web portal — see the referrer notified, reward marked owed

All in under ten minutes. End to end. Every consequential decision touched by a human.
