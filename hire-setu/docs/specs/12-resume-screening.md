# Resume Screening

When a candidate applies, the system extracts text from their resume, asks **Microsoft Foundry** (via `ILLMProvider`) to score it against the job description, and surfaces the result on the dashboard with a rationale. This document defines the contract.

Note: the score is decision *support*, not a decision. HR always reviews scored applicants on the dashboard before advancing or rejecting — the system never auto-advances or auto-rejects based on the AI score.

---

## Trigger

A `CandidateApplied` event triggers `screen_application` as a background task. The dashboard shows the application as "Screening..." until it completes (typically 5–15 seconds).

---

## Inputs

To score an application, the system loads:

- The candidate's resume text (extracted at upload time via `IResumeParser`)
- The job's currently-approved `JobDescription` (summary, responsibilities, requirements, nice-to-haves)
- The screening prompt template from `config/templates/screening_prompt.txt`
- The screening rules from `config/screening.yaml` (weights, score bands)

---

## Output Schema

The LLM is instructed to return:

```
score        : int (0-100)
rationale    : string (2-4 sentences)
strengths    : list of strings (up to 5)
gaps         : list of strings (up to 5)
flags        : list of strings (e.g., "missing_contact", "non-standard_role")
```

The use case persists this as a `ScreeningResult` (only `score` and `rationale` are stored on the entity; strengths/gaps/flags go in a JSON sidecar for dashboard display).

---

## What "Score" Means

The score is a single integer 0–100 indicating overall fit. It's deliberately a single number for sorting and at-a-glance comparison.

Score bands are configured, not derived:

```yaml
screening:
  score_band_strong: 80   # >= this is STRONG
  score_band_maybe: 50    # >= this is MAYBE; below is WEAK
  auto_reject_threshold: 30   # below this, hide from default view
```

The bands drive dashboard color coding and filtering. They never auto-reject — that's always a human decision.

---

## The Prompt

The prompt template (lives in `config/templates/screening_prompt.txt`) instructs the LLM to:

1. Read the job description fields
2. Read the resume text
3. Score the candidate's fit (0–100) considering: skills match, experience match, role-level fit, location/work-type compatibility
4. Provide a short rationale citing specifics from both texts
5. List strengths and gaps grounded in evidence (not made up)
6. Flag anomalies (missing required info, mismatched seniority, etc.)
7. Return structured output

Key prompt rules to avoid bad behavior:
- "Score based only on the resume content; don't infer demographics"
- "Don't penalize for missing nice-to-haves; only for missing requirements"
- "Cite a phrase from the resume in your rationale to ground the claim"

---

## Bias Mitigation

Resume screening at scale is where bias creeps in. MVP-level mitigations:

- The prompt is explicit about not using name, gender, age, school prestige, or location-as-proxy for hiring decisions
- The score is paired with a rationale — recruiters see *why*, not just the number
- Strengths and gaps must cite resume text — limits the LLM's ability to fabricate
- Recruiters can override the score with a one-click "this is a strong candidate" flag
- Periodic audit: random samples of scored resumes are reviewed by humans (out of MVP scope, but the data is there for it)

Future: dual-pass scoring with name and other PII redacted, comparing scores to flag drift.

---

## Idempotency and Re-Screening

- Screening is automatic and runs once per application by default
- The recruiter can trigger a re-screen from the dashboard (e.g., after editing the JD)
- Each re-screen creates a new `ScreeningResult` row — old results are kept for audit
- The "current" score is the most recent result

If the JD has been edited since the last screen, the dashboard shows a "stale score" warning until re-screened.

---

## Resume Parsing

Resume parsing happens at upload time, separately from screening:

- The `IResumeParser` port accepts file bytes + MIME type, returns plain text
- MVP supports PDF and DOCX
- Parsing is best-effort — if it fails, the resume is stored, the application is still created, but `parse_status` is `failed` and a warning shows in the dashboard

When parsing fails, screening can't run. The recruiter gets a flag: "Resume couldn't be parsed; review manually."

Future: AI-powered parsing that handles scanned PDFs, images, irregular formats.

---

## Failure Modes

| Failure | Behavior |
|---------|----------|
| Microsoft Foundry unavailable | Retry per config; on exhaustion, mark screening failed, dashboard flags it, HR can re-trigger |
| Malformed LLM output | Retry with corrective follow-up; same fallback |
| Resume text is empty/garbage | Skip LLM call, write a `ScreeningResult` with score 0 and rationale "Resume could not be read" |
| Resume too long (token limit) | Truncate to fit context window, note in rationale |
| Job description missing/invalid | Programming error — raise loudly, this shouldn't happen |

Screening failure never blocks the pipeline — the application stays in `APPLIED` and HR can review manually.

---

## Observability

Every screening call records (in the `llm_calls` table):

- Model used, version
- Input/output tokens, cost
- Latency
- Retry count
- Outcome
- The score returned

Lets us answer: "What's our cost per screening?", "How long does screening take p95?", "Are scores drifting over time?"

---

## How HR Uses the Score

On the dashboard:

- Applications are sorted by score by default (high to low)
- Score is shown with its band (STRONG / MAYBE / WEAK) and color
- Clicking the score expands the rationale, strengths, gaps, flags
- Referred applicants are visibly tagged with the referrer's name and badge — HR can choose to consider that context
- HR filters, sorts, overrides; every pipeline transition is a deliberate HR action

The score is a starting point, not a verdict. The dashboard makes that clear.

---

## What This System Doesn't Do (and won't, even later)

- **No auto-reject below a threshold.** Even very low scores stay in the pipeline visible to the recruiter. Auto-rejection at the AI layer is where bias becomes legally actionable.
- **No comparing candidates to each other.** The score is per-candidate vs. JD, not relative. (Ranking is a UI concern, derived from sorting.)
- **No predicting "will they accept the offer".** That's a different model, different ethical considerations, out of scope.

---

## Future Enhancements (Out of MVP)

- Multi-aspect scoring (skills score, experience score, location score) instead of one number
- Question-aware screening (recruiter adds 2-3 questions; AI answers from resume)
- Resume + LinkedIn enrichment
- Confidence intervals (low confidence flags for manual review)
- Audit dashboard: distribution of scores by demographic proxy, drift detection
