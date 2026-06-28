# HR Web Portal

**The HR web portal is HR's primary working interface.** It is a Next.js web application that HR opens in a browser. Hiring managers use Telegram, candidates use a public form, referrers receive Telegram alerts — but **HR works in this web portal**. Everything that requires human review, decision, comparison, or bulk handling lives here.

It is HR's single source of truth: reviewing incoming requisitions, approving AI-generated JDs, publishing jobs, tracking applicants through the pipeline, managing referrals, and marking rewards as paid.

This document specifies what the web portal does, not how the UI looks pixel-by-pixel. UI design lives in Figma; this spec covers behavior, screens, and the API contract.

---

## Why a Web Portal (and Not Telegram) for HR

HR's work is fundamentally different from hiring manager work:

| Aspect | Hiring Manager (Telegram) | HR (Web Portal) |
|--------|---------------------------|-----------------|
| Frequency | Occasional — raises a requisition now and then | Continuous — review queue, multi-applicant pipelines |
| Workload per session | One requisition at a time | Dozens of items across many roles |
| Information density | Linear conversation | Tables, side-by-side comparisons, filters, sorts |
| Actions | Submit one form | Approve / reject / edit / publish / advance / annotate |
| Audit visibility needed | Status of own requisitions | Full review history, every transition, all notifications |

A chat interface is wrong for HR's workload. A web portal is right.

HR does receive **short Telegram pings** ("new requisition R-1042 pending review — open portal") — but every actual decision happens in the portal.

---

## Who Uses It

For MVP: HR (single persona, one company). HR sees and decides on everything.

Hardcoded "demo HR" identity in MVP; real auth and per-user role assignment are future concerns.

---

## Screens (Information Architecture)

```
/                       — Home: review queue + active requisitions overview
/requisitions/<id>      — Requisition detail: status, review history, JD, applications
/applications/<id>      — Application detail: candidate, resume, screening, referrer, history
/jobs                   — All published jobs with portal posting status
/referrals              — Referral system view: employees, invitations sent, hires, rewards
/candidates             — Candidate search across all applications (future)
```

Six screens for MVP. Anything beyond that is feature creep.

---

## Screen: Home (Review Queue + Overview)

HR's landing page. Split into two stacked sections.

### Section 1: Pending Review Queue (top, prominent)

Anything that needs HR's attention right now, surfaced first.

**Items shown:**
- Requisitions in `SUBMITTED` (awaiting requisition review)
- Jobs in `JD_READY_FOR_HR_REVIEW` (awaiting JD review)

**Per item:**
- Type badge (Requisition / JD)
- Role, hiring manager name, time waiting
- Inline quick actions:
  - For requisitions: "Approve" and "Reject" (Reject opens a small modal for the reason)
  - For JDs: "Review" (deep-links to the requisition detail's JD section)

The queue is the most important thing on the dashboard — empty queue = "all caught up, nice."

### Section 2: All Active Requisitions

**Shows:**
- All requisitions, sorted by most recently updated
- One row per requisition with: role, collar type, location, status, count of applicants, count of "STRONG" applicants
- Status badge (Submitted / HR Reviewing / Approved / Rejected / Published / Closed / JD Failed)
- Quick filters: status, collar type, urgency

**Actions:**
- Click row → requisition detail
- For `JD_GENERATION_FAILED`: inline "Retry JD" button

**Empty state:**
- Friendly message + a one-line pointer for hiring managers ("they raise requisitions via the Telegram bot with `/new`")

---

## Screen: Requisition Detail

HR's working surface for one requisition.

**Sections:**

1. **Requisition Info** (read-only)
   - All fields the hiring manager submitted
   - Who submitted, when

2. **Review** (HR-in-the-loop gate #1)
   - Visible in any status; behavior depends on status
   - For `SUBMITTED` / `HR_REVIEWING`: Approve and Reject buttons; Reject opens a modal for a mandatory reason
   - For other statuses: shows the **review history** — every past decision with reviewer, timestamp, and reason text where applicable

3. **Job Description** (HR-in-the-loop gate #2)
   - Status indicator: Generating / Ready for Review / Approved / Failed
   - When ready: full JD with inline edit capability
   - Buttons: Approve, Edit & Approve, Regenerate, Regenerate with instructions
   - Version history (older versions accessible; the most recent HR-approved one is the active one)
   - Comparison view between two versions

4. **Publishing Status** (after JD approval)
   - "Publish" button (visible only when JD is approved)
   - Per-portal status: Pending / Success (with public URL) / Failed (with reason)
   - "Republish" per portal for failures
   - **Referral fan-out indicator**: count of referral invitations sent, breakdown by channel

5. **Applicants** (after publication)
   - Sorted by screening score (high to low) by default
   - One row per application: name, score (with band color), pipeline stage, applied date, **referrer (if any)** with a badge
   - Filters: stage, score band, source (direct / referred), has-resume-parsing-flag
   - Bulk actions: Shortlist selected, Reject selected (with reason)

---

## Screen: Application Detail

For one specific application.

**Sections:**

1. **Candidate Info**
   - Name, contact info, declared collar type
   - Resume preview (download link, original file)
   - Parsed text (collapsed by default, expandable)
   - **Referrer info** (if any): referring employee's name, department, source (referral link vs. manual entry), referral creation timestamp

2. **Screening Result**
   - Score (large, color-coded)
   - Rationale
   - Strengths and gaps (lists)
   - Flags (if any)
   - "Re-screen" button

3. **Pipeline**
   - Current stage with timeline of past transitions
   - Action buttons: Shortlist / Move to Interview / Offer / Hire / Reject
   - Rejection requires a reason
   - Hiring this candidate (when they have a referrer) shows a confirmation: "This will mark a reward of <amount> as owed to <referrer name>."

4. **Notification History**
   - Every message the system has sent to this candidate
   - Channel, status, timestamp, message preview
   - "Send message" button for ad-hoc outreach (future)

---

## Screen: All Jobs

Quick read of every published job and its portal status.

- One row per job: role, public URL, postings (per-portal status), applicant count, **referral invitations sent / hires from referrals**
- Click → requisition detail

---

## Screen: Referrals

The referral system's own view, organized by the employee directory.

**Sections:**

1. **Top Referrers**
   - Leaderboard of employees by successful hires (or by applications received, configurable)
   - Helpful for HR to recognize active referrers

2. **Active Invitations**
   - All current open jobs and how many invitations were sent per employee
   - Per row: employee name, department, job(s) they were invited to, invitation status, last interaction

3. **Pending Rewards**
   - All rewards in `OWED` state
   - Per row: referrer, candidate hired, job, amount, date hired
   - Action: "Mark Paid" (manual in MVP, captures who marked and when)

4. **Employee Directory** (read-only view in MVP)
   - All employees currently in the system
   - Filterable by department, active status
   - "Re-import from CSV" action for HR to refresh the directory

---

## API Contract (Dashboard → Backend)

The dashboard never talks to portals, channels, or LLMs directly. Every action goes through one of our HTTP endpoints in `interfaces/api/v1/routers/`.

| Endpoint | Method | Use case behind it |
|----------|--------|--------------------|
| `/requisitions` | GET | list with filters (includes review queue filter) |
| `/requisitions/{id}` | GET | detail with review history |
| `/requisitions/{id}/approve` | POST | `approve_requisition` |
| `/requisitions/{id}/reject` | POST | `reject_requisition` (reason required) |
| `/jobs/{id}` | GET | detail with all JD versions |
| `/jobs/{id}/jd/approve` | POST | `approve_jd` (with optional inline edits) |
| `/jobs/{id}/jd/regenerate` | POST | `regenerate_jd` (with optional instructions) |
| `/jobs/{id}/publish` | POST | `publish_job` |
| `/applications` | GET | list (by job, optionally filter by source / referrer) |
| `/applications/{id}` | GET | detail (includes referrer info if any) |
| `/applications/{id}/advance` | POST | `advance_application` |
| `/applications/{id}/rescreen` | POST | re-trigger `screen_application` |
| `/referrals/top` | GET | top referrer leaderboard |
| `/referrals/invitations` | GET | active invitations grouped by job |
| `/referrals/rewards` | GET | list rewards by status |
| `/referrals/rewards/{id}/mark-paid` | POST | mark a reward as paid (manual) |
| `/employees` | GET | list employees (filterable) |
| `/employees/reimport` | POST | re-load from `config/employees.csv` |

Every endpoint:
- Returns typed Pydantic responses (defined in `interfaces/api/v1/schemas/`)
- Calls exactly one use case
- Maps domain exceptions to HTTP status codes

No business logic in the routers — they translate, they don't decide.

---

## Real-Time Updates

Background tasks (JD generation, screening, portal posting) finish asynchronously. The dashboard needs to reflect their results without forcing a refresh.

MVP approach: **simple polling**. The dashboard polls the relevant endpoint every few seconds while a "Generating..." or "Pending..." state is visible. Stops polling when the state changes.

Future: Server-Sent Events or WebSocket for push updates. Not worth the complexity for MVP scale.

---

## Frontend Stack

- **Next.js** (App Router) — server components where possible
- **Tailwind CSS** + **shadcn/ui** — fast to build, looks polished
- **TanStack Query** — data fetching, caching, polling
- **Zod** — schema validation on the frontend mirrors Pydantic on the backend
- **TypeScript** — non-negotiable

Lives in a separate folder: `frontend/` at the repo root, not under `src/` (which is Python-only).

---

## Frontend Project Structure (sketch)

```
frontend/
├── app/                       — Next.js app router pages
│   ├── page.tsx               — Home (requisitions list)
│   ├── requisitions/[id]/
│   ├── applications/[id]/
│   └── jobs/
├── components/
│   ├── ui/                    — shadcn primitives
│   ├── requisition/           — domain-specific components
│   ├── application/
│   └── job/
├── lib/
│   ├── api.ts                 — typed API client
│   ├── schemas.ts             — zod schemas matching backend
│   └── format.ts              — date, money, etc.
├── styles/
└── public/
```

Same principles apply: small files, one concept per file, no dumping grounds.

---

## State Management

- **Server state** (data from the backend) → TanStack Query
- **URL state** (filters, selected tabs) → URL query params
- **Local UI state** (modal open, form fields) → React state, kept local

No Redux, no Zustand, no global stores. The simplest thing that works.

---

## Authorization

MVP: no auth. The dashboard runs on internal hosting; the API trusts every request.

When real auth comes (out of MVP): backend issues JWTs, frontend stores in httpOnly cookies, role-based UI visibility.

---

## What the Dashboard Doesn't Do (MVP)

- No candidate-facing UI (that's a separate public form)
- No mobile-optimized layouts (desktop-first; mobile is a future polish)
- No analytics or dashboards-of-numbers (defer until real usage)
- No theming, no dark mode toggle (default to whatever looks good)
- No bulk import/export
- No notifications inside the dashboard ("3 new applicants" badges) — the home page is the badge

---

## Why a Single Portal, Not Many

A single HR web portal with the six screens above is the smallest thing that delivers the "single source of truth" claim from the PDF. Adding more screens (analytics, candidate search, calendar) is real work that distracts from making the core flow work. Build the spine, prove it, then extend.

---

## The Three Interfaces of HireSetu (Recap)

For context, the system has three distinct interfaces — each chosen for its user's actual workflow:

| Audience | Interface | Why |
|----------|-----------|-----|
| **Hiring Managers** | Telegram bot | Occasional, mobile-first, conversational. They want to raise a requisition in 90 seconds without logging into anything. |
| **HR** | This web portal | Continuous, dense, decision-heavy work. Needs queues, tables, comparisons, audit trails. |
| **Candidates** | Public web form + email/Telegram | Standard application UX. White-collar gets email notifications; blue-collar gets Telegram DMs. |

Each interface is the right shape for its audience. None tries to be everything.
