# Portal Publishing

When a job is published, the system fans out the post to every enabled portal in parallel. Each portal is an adapter implementing `IJobPortalAdapter`. MVP ships with one portal: **Google for Jobs**.

This document defines the adapter contract, how Google for Jobs works specifically, and the pattern future portals follow.

---

## How a Publish Happens

```
Recruiter clicks "Publish"
         ↓
publish_job use case marks Job.status = PUBLISHED
         ↓
JobPublished event emitted
         ↓
Subscriber spawns one background task per enabled portal
         ↓
Each task calls IJobPortalAdapter.post_job(job)
         ↓
Each task records the result (success URL or failure reason)
in portal_postings
```

All portals run in parallel, capped by `background.max_concurrent_portal_posts`. One portal failing doesn't affect the others.

---

## The Adapter Contract

`IJobPortalAdapter` is fully defined in [05-ports-contracts.md](05-ports-contracts.md). Recap:

- `name` — unique identifier
- `post_job(job)` — return `PortalPostingResult`
- `unpublish(posting_id)` — best-effort takedown

Implementation rules:
- One adapter per file in `infrastructure/portals/`
- Adapter is stateless — config injected at construction, no instance mutation
- Adapter does its own retries internally per config
- Adapter never raises on portal-level failures — failures are returned in the result
- Adapter raises only on programming errors (e.g., missing config, malformed job)

---

## MVP Portal: Google for Jobs

### How It Works

Google for Jobs doesn't have an "API to post a job". Instead:

1. We host a public HTML page for the job (e.g., `https://hiresetu.example.com/jobs/<slug>`)
2. The page includes [schema.org JobPosting](https://schema.org/JobPosting) structured data as JSON-LD
3. Google's crawler discovers the page (via sitemap submission or natural crawl)
4. The job appears in Google for Jobs results

This is **free, no API key, no rate limits**.

### The Adapter's Responsibilities

The Google for Jobs adapter:

1. Renders the job to HTML using a Jinja template
2. Embeds JSON-LD structured data matching the schema.org JobPosting spec
3. Writes the file to a public-facing directory (or commits to a static-hosted location)
4. Returns the public URL as the posting result

It does NOT call any external API. The "portal" is our own web server.

### The HTML Template

Lives in `config/templates/job_page.html.j2`. Includes:

- The job description (visible text)
- The JSON-LD block with all required schema.org JobPosting fields
- A clear apply CTA pointing to our application form

Required JSON-LD fields (per Google's spec):
- `title`
- `description` (HTML allowed)
- `datePosted` (ISO 8601)
- `validThrough` (defaults to 30 days from posting)
- `employmentType`
- `hiringOrganization` (from company config)
- `jobLocation`
- `baseSalary` (when budget is set)

Optional but recommended:
- `directApply: true` if applying happens on our site
- `industry`, `occupationalCategory`

### The Sitemap

A `sitemap.xml` is generated alongside, listing all published jobs. The sitemap URL is submitted to Google Search Console once per environment. After that, new jobs are discovered automatically.

### Unpublishing

To take a job down, the page returns HTTP 410 Gone (or 404). Google removes it from results on next crawl. The adapter handles this by marking the slug as deleted in our routing layer; the page renders the takedown response.

---

## Adapter Anatomy (Google for Jobs)

The adapter has three small files (not one big one):

```
infrastructure/portals/google_for_jobs/
├── adapter.py        — implements IJobPortalAdapter; orchestrates the others
├── html_renderer.py  — Jinja template loading + rendering
└── sitemap.py        — sitemap.xml generation/update
```

Splitting like this keeps each file focused. The `adapter.py` is the public interface; the others are private helpers.

---

## Future Portals (Sketch)

When we add a paid portal like Naukri, the pattern is identical:

```
infrastructure/portals/naukri/
├── adapter.py        — implements IJobPortalAdapter
├── client.py         — HTTP client wrapping the Naukri API
└── mapper.py         — domain Job ↔ Naukri payload translation
```

- `adapter.py` is the contract-facing file
- `client.py` handles HTTP, auth, retries
- `mapper.py` translates between our domain and the portal's schema

Same pattern. Different I/O.

---

## Per-Portal Configuration

Every portal entry in `config/portals.yaml` has at minimum:

```yaml
google_for_jobs:
  enabled: true
  base_url: "https://hiresetu.example.com"
  page_template: "config/templates/job_page.html.j2"
  output_dir: "public/jobs"
  default_validity_days: 30
```

Plus whatever adapter-specific keys it needs.

---

## Result Recording

After each `post_job` call, the use case writes a row to `portal_postings`:

- One row per (job, portal) per attempt
- Successful re-posts insert new rows; we don't update old ones
- Failures store the reason verbatim so the recruiter can see "Naukri rejected: invalid_location"

The dashboard reads this table to show per-portal status alongside each job.

---

## Retry Policy

Per portal, configurable:

- `retries` — how many times to retry on transient failures
- `retry_backoff_seconds` — exponential base
- `retry_on` — which error categories trigger a retry (network, 5xx) vs. fail fast (4xx)

The adapter handles its own retries internally. The use case sees only the final result.

---

## Idempotency

Re-publishing a job (e.g., recruiter clicks Publish twice) must not create duplicate postings:

- Each portal posting carries an idempotency key derived from `(job_id, portal_name, content_hash)`
- The adapter checks for an existing posting with the same key before posting
- If found, returns the existing posting's URL (success, not a fresh post)

For Google for Jobs, content_hash includes the JD text — so a JD edit + re-publish writes a new HTML file and counts as a new posting (Google re-indexes).

---

## Adding a New Portal: The Checklist

1. Create `infrastructure/portals/<name>/adapter.py` implementing `IJobPortalAdapter`
2. Register it in `infrastructure/portals/registry.py`
3. Add config schema for it under `config/portals.yaml`
4. Add a contract test in `tests/contract/portals/test_<name>.py`
5. Add a row to the documentation listing what fields it requires from the job
6. Enable it in config

No use case changes. No domain changes. No dashboard changes (the dashboard already lists postings dynamically from the table).

---

## What the Adapter Doesn't Do

- Doesn't decide which jobs get posted (use case decides)
- Doesn't talk to other adapters (each is isolated)
- Doesn't read from the database (the use case loads the job and passes it in)
- Doesn't write to the database (the use case writes the result)
- Doesn't know about other portals (no cross-portal logic anywhere)

The adapter has one job: take a domain `Job`, talk to one external system, return the result.

---

## Testability

- **Unit tests**: the HTML renderer and sitemap generator are pure functions — tested with snapshot tests against expected output
- **Adapter tests**: the adapter is tested with an in-memory file system, no real I/O
- **Contract tests** (future, when we add API-backed portals): tested against recorded HTTP responses or a sandbox account

Each layer of testing covers what the layer below can't.
