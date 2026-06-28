# Configuration

Every value that anyone might want to change — a URL, a timeout, a retry count, a model name, a feature toggle, a template — lives in configuration. Never hardcoded inside a function. Never scattered across multiple files.

This document defines where config lives, how it's loaded, and what's configurable.

---

## The Three Layers

Config is resolved in this order; later layers override earlier ones:

```
1. Code defaults     — sensible fallbacks baked into the Settings class
2. config/*.yaml     — human-readable, version-controlled configuration
3. Environment vars  — secrets and per-environment overrides (highest priority)
```

This means the app boots with no config files and no env vars (using defaults), but those defaults are deliberately minimal and safe.

---

## Where Config Lives

```
config/
├── settings.py          # Pydantic Settings class — types, defaults, env binding
├── portals.yaml         # Which portals are enabled, per-portal settings
├── channels.yaml        # Which channels are enabled, per-channel settings
├── llm.yaml             # LLM provider settings (Microsoft Foundry in MVP)
├── pipeline.yaml        # Pipeline thresholds (score bands, screening rules)
├── referral.yaml        # Referral matching rules, reward policy
├── hr.yaml              # HR reviewer identities, review SLA reminders
├── employees.csv        # Seed file: existing employees (MVP source of truth)
├── templates/           # Message templates referenced from YAML
│   ├── candidate_shortlisted.email.txt
│   ├── candidate_rejected.email.txt
│   ├── candidate_shortlisted.telegram.txt
│   ├── candidate_rejected.telegram.txt
│   ├── job_broadcast.telegram.txt
│   ├── referral_invitation.telegram.txt
│   ├── referral_invitation.email.txt
│   ├── referrer_applicant_received.telegram.txt
│   ├── referrer_hire_success.telegram.txt
│   ├── manager_requisition_approved.telegram.txt
│   ├── manager_requisition_rejected.telegram.txt
│   ├── hr_new_requisition.telegram.txt
│   ├── hr_jd_ready.telegram.txt
│   └── jd_prompt.txt
└── logging.yaml         # Log levels per module
```

Templates are files, not YAML strings — they're long and easier to edit standalone.

---

## The Single Settings Object

`config/settings.py` defines one `Settings` class (Pydantic) that holds all configuration. Every part of the codebase reads config through this object. Nothing else reads YAML or env vars directly.

The class is:
- **Typed** — every field has a type; load fails if a value doesn't match
- **Validated** — invariants (e.g., min ≤ max) checked at load time
- **Nested** — sub-sections (`settings.portals.google_for_jobs`, `settings.llm.provider`)
- **Immutable** at runtime — config is loaded once at startup

The DI container constructs `Settings` once and injects pieces of it into adapters and use cases.

---

## What's Configurable (Inventory)

This is the authoritative list of every knob in the system. If you find yourself wanting to change behavior, the value should be here.

### Application
- `app.env` — `development | staging | production`
- `app.host`, `app.port` — where the HTTP server listens
- `app.public_base_url` — used to build public job URLs
- `app.demo_user_id` — hardcoded recruiter for MVP

### Database
- `db.backend` — `sqlite | sqlserver` (MVP: `sqlite`)
- `db.url` — connection string; SQLite path in MVP, SQL Server ODBC connection string later (env var override)
- `db.echo_sql` — log SQL statements (dev only)
- `db.pool_size` — connection pool size (no-op for SQLite, used for SQL Server)
- `db.pool_max_overflow` — pool overflow limit

### File Storage
- `storage.backend` — `local | azure_blob` (MVP: `local`)
- `storage.local_path` — where files go when backend is `local`
- `storage.azure_blob.account_name` — Azure storage account
- `storage.azure_blob.container` — container name (e.g., `resumes`)
- `storage.azure_blob.connection_string_env` — env var name holding the connection string (secret)
- `storage.azure_blob.signed_url_expiry_seconds` — for download links
- `storage.max_file_size_bytes` — upload limit (applies to any backend)

### LLM
- `llm.provider` — `microsoft_foundry` (MVP); pluggable
- `llm.foundry.endpoint` — Azure AI Foundry endpoint URL (env var override)
- `llm.foundry.deployment_name` — the deployed model name in your Foundry project
- `llm.foundry.api_version` — Azure API version
- `llm.foundry.api_key_env` — env var name for the key (secret)
- `llm.timeout_seconds`
- `llm.max_retries`
- `llm.retry_backoff_seconds`
- `llm.temperature`
- `llm.max_output_tokens`

### Portals
Each portal entry in `config/portals.yaml` has:
- `enabled` — boolean
- Adapter-specific settings (e.g., for Google for Jobs: `base_url`, page template path)

MVP entry:
```yaml
google_for_jobs:
  enabled: true
  page_template: "config/templates/job_page.html.j2"
```

### Channels
Each channel entry in `config/channels.yaml` has:
- `enabled` — boolean
- `kind` — `messaging` or `broadcast`
- Adapter-specific settings

MVP entries:
```yaml
resend:
  enabled: true
  kind: messaging
  from_address: "jobs@hiresetu.example.com"
  api_key_env: "RESEND_API_KEY"

telegram_dm:
  enabled: true
  kind: messaging
  bot_token_env: "TELEGRAM_BOT_TOKEN"

telegram_broadcast:
  enabled: true
  kind: broadcast
  bot_token_env: "TELEGRAM_BOT_TOKEN"
  channel: "@hiresetu_jobs"
```

### Channel Routing
- `routing.white_collar` — ordered list of channel names to try (`["resend", "telegram_dm"]`)
- `routing.blue_collar` — ordered list (`["telegram_dm", "resend"]`)

The use case tries them in order until one succeeds.

### Pipeline / Screening
- `screening.score_band_strong` — minimum score for `STRONG` (default: 80)
- `screening.score_band_maybe` — minimum score for `MAYBE` (default: 50)
- `screening.auto_reject_threshold` — below this, application auto-moves to a "weak" filter view (default: 30)

### Referral
- `referral.matching.same_department_priority` — bool; alert employees in the same department first
- `referral.matching.min_skill_overlap` — number of skills the employee shares with the requisition before they're eligible
- `referral.matching.role_family_tags` — mapping from job role keywords to employee tags
- `referral.matching.max_invitations_per_job` — cap to avoid spamming the whole company (default: 25)
- `referral.matching.exclude_same_employee_as_candidate` — bool, always true; safety check
- `referral.reward.amount_white_collar` — default reward amount for white-collar referral hires
- `referral.reward.amount_blue_collar` — same for blue-collar
- `referral.reward.currency` — ISO 4217
- `referral.link.token_length` — length of the unique referral token (default: 16)
- `referral.link.base_path` — URL path under `app.public_base_url` (default: `/apply`)

### HR
- `hr.reviewers` — list of HR identities allowed to approve/reject (Telegram handles, names)
- `hr.review_sla.requisition_hours` — when to remind HR if a requisition hasn't been reviewed (default: 24)
- `hr.review_sla.jd_hours` — same for pending JD reviews

### Templates
- `templates.broadcast` — path to broadcast template
- `templates.notifications.<event>` — path per event/channel pair
- `templates.jd_prompt` — path to JD generation prompt

### Telegram Intake Bot
- `telegram.intake.bot_token_env` — env var name for the bot token
- `telegram.intake.webhook_path` — path under our public URL
- `telegram.intake.webhook_secret_env` — env var for the webhook secret
- `telegram.intake.session_timeout_minutes` — abandon stale intake conversations

### Logging
- `logging.level` — default level
- `logging.format` — `json | console`
- `logging.per_module` — per-module overrides

### Background Work
- `background.max_concurrent_portal_posts` — fan-out limit per job publish
- `background.task_timeout_seconds`

---

## Secrets vs. Config

Two clear rules:

1. **Anything secret** (API keys, tokens, passwords) → env var only. YAML references the env var name, never the value.
2. **Anything non-secret** → YAML.

In YAML:
```yaml
resend:
  api_key_env: "RESEND_API_KEY"   # the *name* of the env var, not the value
```

The adapter resolves the env var when it instantiates.

---

## How Adapters Receive Their Config

Adapters never read settings directly. The pattern is:

1. The DI container constructs the `Settings` object.
2. For each enabled adapter, the registry constructs the adapter and passes only its slice of config.
3. The adapter stores its config and uses it during operation.

This keeps adapters self-contained and easy to unit test — pass a config dataclass, get a working adapter.

---

## Config Changes That Need a Restart

Most config is read at startup and bound into adapters. Changing values requires a restart. This is intentional — hot reload adds complexity, and for MVP we'd rather have predictable behavior.

Future: feature flags (toggle behavior without restart) will be a separate concern — likely a small flags subsystem reading from a fast store (Redis), not the same as configuration.

---

## Validation Behavior

Config is validated **at startup, before serving any traffic**:

- Missing required env var → fail fast with a clear message naming the var
- Invalid YAML structure → fail fast with the path to the offending field
- Cross-field invariants (e.g., min > max, referenced template file not found) → fail fast
- Adapter listed as enabled but its required env var is missing → fail fast

A misconfigured system never silently boots into a degraded state. It either runs correctly or refuses to start.

---

## Adding a New Configurable Value

The recipe:

1. Add the field to `Settings` in `config/settings.py` with a default and type.
2. If it's adapter-specific, add it under the adapter's section in the relevant YAML.
3. If it's a secret, document the env var name in `.env.example`.
4. Use it through the settings object — never re-read YAML.

If you're tempted to put a literal in code, this is the recipe to follow instead.

---

## The Why

A configurable system is one where someone — a future you, a teammate, an SRE — can change behavior without writing code. That's the difference between "the prompt is on line 47 of `screening.py`" and "the prompt is in `config/templates/screening.txt`, version-controlled, swappable, A/B-testable". Build the second kind from day one.
