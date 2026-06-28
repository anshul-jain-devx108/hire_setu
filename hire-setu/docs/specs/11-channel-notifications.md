# Channels and Notifications

Channels are how the system talks to candidates and how it broadcasts jobs. Every channel sits behind one of two ports — `IMessagingChannel` (one-to-one) or `IBroadcastChannel` (one-to-many).

MVP ships with three channel adapters:

| Adapter | Port | Used for |
|---------|------|----------|
| Resend | `IMessagingChannel` | Email to white-collar candidates |
| Telegram DM | `IMessagingChannel` | DM to blue-collar candidates (and hiring managers for system notices) |
| Telegram Broadcast | `IBroadcastChannel` | Posting jobs to the public Telegram channel |

---

## When Notifications Fire

Notifications are reactions to domain events. Different subscribers handle different audiences — candidates, hiring managers, HR, and referring employees.

### Candidate Notifications (`notify_candidate`)

| Event | Notification |
|-------|--------------|
| `CandidateApplied` | "Thanks for applying — we'll review and get back to you." |
| `ApplicationAdvanced → SHORTLISTED` | "Great news, you've been shortlisted for <role>." |
| `ApplicationAdvanced → INTERVIEWING` | "Interview details for <role>." |
| `ApplicationAdvanced → OFFERED` | "We'd like to offer you the role of <role>." |
| `ApplicationHired` | "Welcome to <company>!" |
| `ApplicationRejected` | "Thanks for applying — we won't be moving forward this time." |

### Hiring Manager Notifications (`notify_hiring_manager`)

Always delivered via Telegram DM (the manager's primary channel).

| Event | Notification |
|-------|--------------|
| `RequisitionApprovedByHR` | "HR approved <REQ-ID>. JD generation started." |
| `RequisitionRejectedByHR` | "HR sent <REQ-ID> back. Reason: <text>. /revise <REQ-ID> to update." |
| `JobPublished` | "Your role <REQ-ID> is live. Public page: <url>." |
| `ApplicationHired` (for their requisition) | "Position <role> filled — congrats!" |

### HR Notifications (`notify_hr`)

HR does their work in the **web portal**, not on Telegram. The portal's review queue is the persistent surface — it always reflects pending items.

In addition, HR receives short **Telegram DM pings** to every reviewer in `config/hr.yaml` so they don't have to keep the portal open all day. Every ping is a one-line nudge with a deep link back to the portal.

| Event | Telegram ping (short) | Portal surface |
|-------|------------------------|----------------|
| `RequisitionRaised` | "📥 New requisition <REQ-ID> from <manager> — open portal" | Appears in the review queue at top of Home |
| `RequisitionRevised` | "🔄 <REQ-ID> revised by <manager> — re-review" | Re-appears in the review queue |
| `JobDescriptionGenerated` | "📝 JD ready for <REQ-ID> — review" | Job detail shows "Ready for Review" status |
| `JobDescriptionGenerationFailed` | "⚠️ JD generation failed for <REQ-ID> — manual entry" | Job detail shows failure state with retry button |
| SLA reminders | "⏰ <REQ-ID> waiting for review for X hours" | Queue highlights overdue items |

The portal is the source of truth; Telegram is the doorbell.

### Referrer Notifications (`notify_referrer`)

| Event | Notification |
|-------|--------------|
| `ReferralInvitationSent` | "We're hiring a <role> in <department>. Refer using <link>." |
| `CandidateReferred` (their referral applied) | "<candidate name> applied via your referral for <role>." |
| `ReferralResultedInHire` | "Great news — <candidate name> was hired! Reward of <amount> owed." |

### Broadcasts

| Event | Notification |
|-------|--------------|
| `JobPublished` | Broadcast to the Telegram public channel |

---

## Channel Selection

For each candidate notification, the system picks a channel using:

1. **Routing rule** — based on `candidate.declared_collar_type`:
   - White-collar → try `resend` first, fall back to `telegram_dm`
   - Blue-collar → try `telegram_dm` first, fall back to `resend`

2. **Channel availability** — the candidate must have a usable contact for the channel (email for resend, telegram handle for telegram_dm). The first channel in the routing list that the candidate supports is used.

3. **Failure fallback** — if the chosen channel fails (e.g., bounce), the next channel in the routing list is tried.

Routing rules live in `config/channels.yaml`:

```yaml
routing:
  white_collar: ["resend", "telegram_dm"]
  blue_collar: ["telegram_dm", "resend"]
```

---

## Templates

Every (event, channel) pair has a template file under `config/templates/`. Naming convention:

```
config/templates/
├── candidate_applied.email.txt
├── candidate_applied.telegram.txt
├── candidate_shortlisted.email.txt
├── candidate_shortlisted.telegram.txt
├── candidate_rejected.email.txt
├── candidate_rejected.telegram.txt
├── candidate_interviewing.email.txt
├── candidate_interviewing.telegram.txt
├── candidate_offered.email.txt
├── candidate_offered.telegram.txt
├── candidate_hired.email.txt
├── candidate_hired.telegram.txt
├── job_broadcast.telegram.txt
├── manager_requisition_approved.telegram.txt
├── manager_requisition_rejected.telegram.txt
├── manager_job_published.telegram.txt
├── hr_new_requisition.telegram.txt
├── hr_requisition_revised.telegram.txt
├── hr_jd_ready.telegram.txt
├── hr_jd_failed.telegram.txt
├── hr_review_sla_reminder.telegram.txt
├── referral_invitation.telegram.txt
├── referral_invitation.email.txt
├── referrer_applicant_received.telegram.txt
└── referrer_hire_success.telegram.txt
```

Templates are Jinja2 strings with a small, fixed set of variables:

- `candidate.name`, `candidate.first_name`
- `job.role_title`, `job.location`, `job.public_url`
- `company.name`
- `next_step` (free-form, set by the use case)

Email templates have a separate `.subject.txt` partner.

The template engine is loaded once at startup; changes require restart (consistent with config policy).

---

## Adapter: Resend

Sends transactional email via the Resend API.

**Config:**
```yaml
resend:
  enabled: true
  kind: messaging
  from_address: "jobs@hiresetu.example.com"
  reply_to: "hr@hiresetu.example.com"
  api_key_env: "RESEND_API_KEY"
  retries: 3
  timeout_seconds: 10
```

**Behavior:**
- Plain text or simple HTML (Jinja-rendered from templates)
- Returns `DeliveryResult` with Resend's message ID
- Transient failures (network, 5xx) retried per config
- Hard failures (4xx) returned as failure result, no retry

**Bounce handling:**
- Resend webhook (registered separately) marks the candidate's email as bouncing
- A bouncing email triggers the fallback channel on next notification

---

## Adapter: Telegram DM

Sends direct messages to candidates or hiring managers via the same bot used for intake.

**Config:**
```yaml
telegram_dm:
  enabled: true
  kind: messaging
  bot_token_env: "TELEGRAM_BOT_TOKEN"
  retries: 3
  timeout_seconds: 10
```

**Behavior:**
- Sends plain text (with optional MarkdownV2 formatting)
- Requires the recipient to have a known `telegram_user_id` — which means they've messaged the bot at least once
- For candidates who haven't messaged the bot yet, the apply form captures a Telegram handle and shows instructions to start the bot before submitting

**The chicken-and-egg problem:**
A candidate might not have a Telegram session with our bot yet. Solutions:
- The application form encourages them to start the bot (via a deep link `t.me/hiresetu_bot?start=apply_<job_id>`)
- If they apply without starting the bot, they get a Resend email instead (fallback per routing rules)
- The next time they message the bot, we link their telegram_user_id to their candidate record

---

## Adapter: Telegram Broadcast

Posts to a public Telegram channel where candidates can subscribe.

**Config:**
```yaml
telegram_broadcast:
  enabled: true
  kind: broadcast
  bot_token_env: "TELEGRAM_BOT_TOKEN"
  channel: "@hiresetu_jobs"
  retries: 3
```

**Behavior:**
- Bot must be an admin in the channel (one-time setup)
- One message per `JobPublished` event
- Message includes role, location, link to the public job page
- Returns `BroadcastResult` with the channel message ID

---

## Adapter Anatomy

Each channel adapter follows the same structure:

```
infrastructure/channels/<name>/
├── adapter.py     — implements the port
├── client.py      — wraps the provider's SDK or HTTP API
└── (optional) bounce_handler.py for webhook-driven feedback
```

- `adapter.py` is what the use case sees
- `client.py` handles auth, retries, network calls
- Splitting keeps each file small and testable

---

## Notification Audit Trail

Every notification attempt writes a row to the `notifications` table (see [07-data-model.md](07-data-model.md)):

- Which application
- Which event triggered it
- Which channel was used
- Success / failure
- The first N chars of the rendered message (for debugging)

Lets the recruiter see "we tried to email this candidate three times, all bounced" without digging through logs.

---

## Rate Limiting and Throttling

Per channel, configurable:
- `rate_limit_per_minute` — across all messages
- `burst` — max simultaneous

The adapter holds a small token bucket internally. When the bucket is empty, calls block or queue (configurable per channel). Critical for Resend's daily caps and Telegram's per-chat limits.

---

## Failure Modes

| Failure | Behavior |
|---------|----------|
| Provider down | Retry per config; on exhaustion, mark notification failed |
| Recipient unreachable (bad email, blocked Telegram bot) | Fail this channel, try the next in the routing list |
| Template render error | Fail loudly — this is a bug, not a runtime failure |
| All channels fail | Mark notification failed, surface a warning in the dashboard |

A failed notification never blocks pipeline progress — the application still advances, the candidate just doesn't get told. The dashboard flags it.

---

## Why This Shape

Three things matter for channels:

1. **Adding one new channel = one new file.** That's the whole adaptive promise.
2. **Routing by collar type isn't hardcoded in the use case.** It's config. Tomorrow a customer says "we want SMS first for blue-collar in Bihar" — that's a config change, not a code change.
3. **Notifications are auditable.** Every one is recorded with enough context to debug bounces, complaints, and "I never got the email" tickets.
