# Job Description Generation

When **HR approves a requisition**, an AI generates the job description. After generation, **HR reviews the JD** — they can approve, edit inline, or request regeneration. The system never publishes a JD that no human has signed off on.

This document defines the prompt contract, output schema, and the rules around HR review, regeneration, and human override.

The LLM provider sits behind `ILLMProvider` — the use case doesn't know it's Microsoft Foundry. MVP uses **Microsoft Foundry (Azure AI Foundry)**.

---

## Trigger

A `RequisitionApprovedByHR` event triggers `generate_jd` as a background task. HR sees a placeholder JD ("Generating...") in the dashboard until it completes, then a "Ready for review" notification.

---

## Inputs to the LLM

The prompt is constructed from the requisition's structured fields:

- Role title
- Collar type
- Department
- Location (city, country, remote flag)
- Employment type
- Experience range (min and max years)
- Skills list
- Headcount
- Budget range (if provided)
- Urgency
- Free-form notes from the hiring manager

Plus:

- The **prompt template** from `config/templates/jd_prompt.txt`
- **Company context** from `config/company.yaml` (name, brief description, values) — gives the JD a consistent voice across roles

The template is a file, not inline code, so a non-developer can tune it.

---

## Output Schema

The LLM is instructed to return a structured object with these fields:

```
summary           : string  (1-2 sentences)
responsibilities  : list of strings (5-8 bullet points)
requirements      : list of strings (4-7 bullet points)
nice_to_haves     : list of strings (0-5 bullet points)
benefits          : list of strings (3-6 bullet points)
```

The LLM call uses Microsoft Foundry's structured output (function calling / JSON schema mode) — the response is parsed into a typed `JobDescription` value object. If parsing fails, retry per the configured policy.

---

## Prompt Template (shape)

The template is parameterized. Its responsibilities:

1. **Set the role** — "You are a senior recruiter writing a job description for an Indian enterprise."
2. **Inject company context** — name, what the company does, values.
3. **Inject requisition fields** — all the structured inputs.
4. **Set tone rules** — concise, factual, no buzzwords, mention specific tools where relevant.
5. **Set length rules** — bullets, not paragraphs; concrete, not vague.
6. **Specify output format** — point at the schema.

The actual template lives in `config/templates/jd_prompt.txt`. It's versioned in git so changes are auditable.

---

## Collar-Aware Tone

Same prompt, different style for blue-collar roles:

- **White-collar:** standard formal JD, technical depth where appropriate
- **Blue-collar:** simpler language, shorter sentences, no jargon, clear answers to "what do I do day-to-day", "what skills do I need", "what's the pay"

The template branches on `collar_type` to load the right style guide. Both style guides are in `config/templates/jd_styles/`.

---

## Validation

After receiving the LLM output:

- Each list must have at least the minimum bullets specified.
- No empty strings.
- No placeholder text ("[insert here]", "TBD", etc.) — checked with a small allowlist of banned tokens.
- Total length under a configurable cap (default: 1500 words).

If validation fails:
- Retry up to `llm.max_retries` times with a "your previous response didn't meet the requirements" follow-up.
- After retries exhausted, mark the job as `JD_GENERATION_FAILED`, notify the recruiter, and let them write the JD manually.

---

## Idempotency and Regeneration

- A job has at most one in-flight JD generation at a time.
- The recruiter can request a regeneration from the dashboard. This creates a new version (incrementing `job_descriptions.version`), keeping the old one for comparison.
- The active JD for a job is always the highest-version row.

---

## HR Review (Human-in-the-Loop)

After generation, the job sits in `JD_READY_FOR_HR_REVIEW`. HR is notified via Telegram DM: "JD ready for R-1042 — review here: <dashboard link>". The job cannot proceed to publishing until HR acts.

HR has three options:

1. **Approve** — JD becomes the active, locked description. Publish button enables.
2. **Edit and approve** — HR edits any field inline; a new version is saved with `generated_by = human` (`llm_provider`/`llm_model` are nullable in this case). On save, status moves to `JD_APPROVED`.
3. **Regenerate with instructions** — HR provides optional guidance ("make it shorter", "emphasize remote-friendly", "drop the AWS requirement"). The system re-runs generation with the instruction appended to the prompt and produces a new version.

Every regeneration creates a new `JobDescription` row (incrementing `version`). HR can compare versions side-by-side and revert to any prior one. The "active" JD is whichever HR has approved.

The "request regeneration with instructions" path appends the instruction to the prompt — the template has an `<instructions>` slot for it.

---

## Cost and Observability

Every LLM call records:
- Model used
- Input tokens, output tokens
- Latency
- Retry count
- Outcome

Stored in a `llm_calls` table (also append-only, separate from domain). Lets us answer "what's our cost per JD?" and "which prompts are failing most?" without instrumenting the use case.

This is in `infrastructure/llm/`, not the domain — the domain doesn't care about costs.

---

## Why a Versioned Prompt

The prompt is the highest-leverage piece of code in the AI pipeline. We treat it like code:

- Lives in `config/templates/`, version-controlled
- Changes go through code review
- The currently-deployed prompt version is recorded with each JD generation (in `job_descriptions.prompt_version`)
- Lets us A/B test prompts later by routing a percentage of requisitions to a variant template

---

## Failure Modes

| Failure | Behavior |
|---------|----------|
| Microsoft Foundry API down | Retry with backoff per config; after retries, mark job `JD_GENERATION_FAILED` |
| Malformed output | Same as above |
| Validation fails (banned tokens, too short, etc.) | Retry with corrective follow-up; after retries, mark failed |
| Budget exceeded | Configurable per-day or per-month cap; over-cap calls fail loudly |
| Foundry rate limit | Honor the retry-after header, queue, exponential backoff |

HR is always notified on failure with a clear "JD generation failed for R-1042 — write manually here: <link>" message.

---

## Why This Matters

The JD is the candidate's first impression of the company. Bad JDs cost real money in missed applicants and wasted screening. Treating JD generation as a contract — structured input, structured output, versioned prompt, measurable failure modes — is what separates "we use AI" from "we use AI reliably."
