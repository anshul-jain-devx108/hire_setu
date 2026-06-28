# Telegram Intake

The Telegram bot is how **hiring managers** raise requisitions. It's a conversational flow — the bot asks one question at a time, validates each answer, and creates the requisition at the end. After submission, **HR reviews the requisition in the web portal** before anything else happens, and the bot relays HR's decision back to the manager on Telegram.

The bot is NOT how HR does their work. HR uses the web portal ([13-recruiter-dashboard.md](13-recruiter-dashboard.md)) for review queues, JD approval, applicant management, and referral tracking — the bot only delivers them short pings ("new requisition in your queue") that link to the portal.

This same bot also handles broadcast posting (see [11-channel-notifications.md](11-channel-notifications.md)), candidate DMs, HR ping notifications, and referral invitations to existing employees. Intake is one of its many jobs — the multi-role bot is intentional, so the company only has to manage one bot identity.

---

## User Experience

```
HM: /new
Bot: Hi! Let's create a new requisition. What's the role title?
HM: Backend Engineer
Bot: White-collar or blue-collar?
     [White] [Blue]
HM: (taps White)
Bot: Which department?
HM: Engineering
Bot: Location? (city + remote OK?)
HM: Bangalore, remote OK
Bot: Employment type?
     [Full-time] [Part-time] [Contract] [Internship]
HM: (taps Full-time)
Bot: Experience required?
     [0-1] [1-3] [3-5] [5+]
HM: (taps 3-5)
Bot: Key skills? (comma-separated)
HM: Python, FastAPI, PostgreSQL, AWS
Bot: How many positions?
HM: 2
Bot: Budget range? (e.g., "15-25 LPA" or "skip")
HM: 25-40 LPA
Bot: Urgency?
     [Normal] [Urgent]
HM: (taps Normal)
Bot: Any additional notes? (or "skip")
HM: Must have async Python experience.
Bot: Here's a summary:
     [shows everything]
     [Confirm] [Edit] [Cancel]
HM: (taps Confirm)
Bot: ✅ Requisition R-1042 submitted.
     Sent to HR for review. I'll let you know once HR decides.
```

### After Submission — HR-in-the-Loop

The requisition goes to HR. The hiring manager waits — they get one of two follow-up messages:

**On HR approval:**
```
Bot: ✅ HR approved R-1042 (Backend Engineer).
     AI is drafting the JD now. I'll ping you when it's published.
```

**On HR rejection:**
```
Bot: ❌ HR sent R-1042 back.
     Reason: "Headcount is too high for this quarter's budget. Please justify
              or reduce to 1."
     Reply /revise R-1042 to update and resubmit.
```

The `/revise R-1042` command re-enters the intake flow, pre-filled with the original answers, letting the manager change only what's needed.

### Supported Commands (updated)

---

## Supported Commands

| Command | Behavior |
|---------|----------|
| `/start` | Welcome message, brief overview |
| `/new` | Begin a new requisition intake flow |
| `/revise <REQ-ID>` | Re-open a rejected requisition for editing, then resubmit |
| `/cancel` | Abort the current flow |
| `/status` | List the manager's recent requisitions and their statuses (including HR review state) |
| `/help` | Show available commands |

Unrecognized text during a flow is treated as an answer to the current question. Outside a flow, it gets a "Try /new or /help" reply.

---

## Conversation State

Telegram itself is stateless. We track conversation state in the database so:
- A mid-flow restart doesn't lose progress
- A manager can resume the flow from the same step after disconnection
- We can clean up stale conversations on a timeout

### State Storage

Conversations are stored in a `telegram_sessions` table (separate from the domain — this is an interface-layer concern):

| Column | Notes |
|--------|-------|
| `telegram_user_id` | PK |
| `flow` | e.g., `requisition_intake` |
| `current_step` | e.g., `role_title`, `collar_type`, ... |
| `collected_data` | JSON of answers so far |
| `started_at`, `updated_at` | |

Sessions older than the configured timeout (default: 30 minutes) are abandoned and cleared on the next interaction.

---

## The Flow Engine

The intake flow is defined declaratively — a list of steps, each with:

- A prompt to ask
- An input type (`text`, `choice`, `number`)
- Choices (for `choice` type)
- Validation rules
- The domain field it maps to

This keeps the flow as **data, not code**. Adding a field or reordering means editing the flow definition, not the bot handler.

### Step Definition Schema (conceptual)

```yaml
- step: role_title
  prompt: "What's the role title?"
  type: text
  validation:
    min_length: 2
    max_length: 100
  maps_to: requisition.role_title

- step: collar_type
  prompt: "White-collar or blue-collar?"
  type: choice
  choices: ["White", "Blue"]
  maps_to: requisition.collar_type

- step: experience
  prompt: "Experience required?"
  type: choice
  choices: ["0-1", "1-3", "3-5", "5+"]
  maps_to: requisition.experience_range
```

Where it lives: `config/intake_flow.yaml` (so non-developers can tweak the flow).

---

## Validation Behavior

Each step validates input on receipt:

- **Invalid input** → bot replies with the failure reason and asks the same question again. The flow doesn't advance.
- **Empty input** → treated as invalid for required fields; for optional fields, "skip" is the explicit way to bypass.
- **Cancel mid-flow** → session cleared, friendly message.
- **Timeout mid-flow** → session expires silently; manager can restart with `/new`.

The summary step lets the manager review everything before confirming. They can either confirm, edit (which re-asks from a specific step), or cancel.

---

## Identity and Authorization

For MVP:
- Any Telegram user can talk to the bot
- The bot maps `telegram_user_id` → `HiringManager` via the `hiring_managers` table
- First time a user talks to the bot, they're auto-registered as a hiring manager with their Telegram username as the handle
- A configurable allowlist (`config/intake.yaml`) restricts who can raise requisitions

Future: proper authentication, role assignment, department mapping from an HRIS.

---

## How It Connects to the System

```
Telegram Bot API
      │
      │ webhook POST
      ▼
interfaces/webhooks/telegram.py        ← receives raw update
      │
      ▼
interfaces/webhooks/telegram_handlers/
      ├── intake_flow.py              ← multi-step conversation
      ├── commands.py                 ← /start, /help, /status
      └── router.py                   ← dispatch based on session.flow
      │
      ▼
application/use_cases/raise_requisition.py  ← only called at flow completion
      │
      ▼
domain/requisition/                   ← entity creation
```

The webhook handler:
1. Receives the raw Telegram update
2. Resolves the session for the user (or starts a new one)
3. Routes to the right handler based on `session.flow` and `session.current_step`
4. The handler validates input, updates session state, sends the next prompt
5. Only at flow completion does it call the `raise_requisition` use case

The use case has no idea Telegram exists. That's the whole point.

---

## Webhook Security

Telegram supports a secret token in the webhook URL (or as a header). It's required:

- `config/telegram.yaml` references `webhook_secret_env`
- The webhook handler validates the secret on every request
- Mismatches return 401 with no body

The webhook URL itself is registered with Telegram via a one-time setup script (`scripts/register_telegram_webhook.py`).

---

## Confirmation and Async Feedback

After the manager confirms:
1. The bot replies immediately: "Requisition R-1042 created."
2. The intake handler calls `raise_requisition`, which emits `RequisitionRaised`.
3. The JD generation subscriber runs in the background.
4. When the JD is ready, a separate notification (still via Telegram, in a DM to the manager) says: "JD ready for R-1042. Review here: <dashboard link>"

The manager isn't blocked on the JD generation — the bot is responsive throughout.

---

## Error Handling

| Situation | Behavior |
|-----------|----------|
| Bot offline (e.g., webhook fails) | Telegram retries delivery automatically. Idempotency keys on the handler prevent duplicate requisitions. |
| Use case throws | Bot apologizes, advises the manager to try again. The error is logged with the session state for debugging. |
| Session corruption (rare) | Bot clears the session, asks the manager to restart with `/new`. |

The bot never shows raw exception messages to the manager. Errors are translated into one of a few short, friendly messages.

---

## Testability

- The flow engine is pure logic — given a state and an input, return the next state and the next prompt. Tested in unit tests with no Telegram dependency.
- The Telegram client is behind a small port (`ITelegramClient`) so handlers can be tested against a fake.
- End-to-end tests replay recorded Telegram update payloads against the webhook handler.

---

## Future Enhancements (Out of MVP)

- Multi-language prompts (Hindi, Tamil, etc.) — flow YAML already supports localization by adding `prompt_<lang>` fields
- Voice messages (transcribed to text) for managers who prefer it
- Image attachments (e.g., a JD draft photo) processed through OCR
- Inline edit during the summary step (jump to any field)
- Templates per role family (e.g., "create a copy of last month's Senior Backend Engineer requisition")
