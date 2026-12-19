---
name: extract-screenshot
user-invocable: true
description: |
  Extracts structured data from any screenshot — CI/CD pipelines, dashboards,
  error dialogs, config pages, monitoring tools, or any application UI.
  Accepts optional tags to guide what to identify and an optional output format
  (defaults to JSON). Strips PII and replaces identifiable values with
  consistent pseudonyms. Outputs a redacted description file and a decode-key.
  Use when user says "extract this screenshot", "parse this image",
  "strip PII from this screenshot", "redact this image",
  "screenshot to JSON", or "/extract-screenshot".
---

# Screenshot Extract

Extract structured data from a screenshot, strip identifiable information,
and output in the requested format.

## Inputs

The user may provide:

1. **Screenshot** — an image file in `input/` (png, jpg, jpeg, webp).
2. **Tags** (optional) — keywords or labels that hint at what to look for
   (e.g., `pipeline, build-steps, errors`, or `dashboard, KPIs, alerts`).
   If no tags are provided, infer the content type from the image.
3. **Description** (optional) — a plain-language description of what the
   screenshot shows or what the user wants extracted. Can be used instead
   of or alongside tags.
4. **Output format** (optional) — `json` (default), `markdown`, or `yaml`.

## Step 1 — Find the screenshot

Look in `input/` for any image file (png, jpg, jpeg, webp). If multiple
images exist, process each one. If no image is found, ask the user to
provide one.

## Step 2 — Identify content type

Using the image, any tags, and any description provided, determine what
the screenshot shows. Examples (not exhaustive):

- CI/CD pipeline (Azure DevOps, GitHub Actions, Jenkins, GitLab CI, etc.)
- Monitoring dashboard (Grafana, Datadog, App Insights, etc.)
- Error dialog or stack trace
- Configuration page or settings panel
- Cloud portal (Azure, AWS, GCP)
- Email or chat thread
- Code editor or diff view
- Any other application UI

## Step 3 — Extract structured data

Read the screenshot and extract all meaningful content into a structured
object. Ignore browser chrome, themes, and non-functional UI decorations.

Always include:

- **image_type**: `"screenshot"`
- **content_type**: What the screenshot shows (e.g., `"CI/CD Pipeline"`,
  `"Monitoring Dashboard"`, `"Error Dialog"`)
- **source**: Platform and page type if identifiable
  (e.g., `"Azure DevOps - Pipeline Build Results"`)
- **extracted_data**: The main structured payload — adapt the schema to
  fit the content. Use descriptive keys and nest logically.
- **ai_review_notes**: A plain-language `summary` of what the image shows,
  plus an `observations` array noting patterns, anomalies, or anything notable.

If the user provided **tags**, ensure the output specifically covers those
areas. For example:
- Tags `errors, warnings` → prioritize extracting error messages and warnings.
- Tags `metrics, KPIs` → prioritize numeric values, thresholds, and status indicators.
- Tags `steps, timeline` → prioritize ordered sequences and durations.

## Step 4 — Identify PII

Scan every extracted value and flag anything that could trace back to a
specific organization, person, or environment:

- Organization, company, or tenant names
- Project and repository names
- Build IDs, run numbers, request IDs, correlation IDs
- Branch names (redact all for consistency)
- URLs containing real domains or identifying path segments
- Usernames, display names, avatar initials, email addresses
- IP addresses, hostnames, server names
- Subscription IDs, resource group names, account numbers
- Any other uniquely identifying strings

## Step 5 — Generate pseudonyms

Assign a random pseudonym to each identified value using these patterns:

| Category | Pattern | Example |
|---|---|---|
| Organization | `org-{nato}-{hex}` | `org-alpha-7x` |
| Project | `proj-{nato}-{hex}` | `proj-bravo-3k` |
| Repository | `repo-{nato}-{hex}` | `repo-charlie-2m` |
| Build/Run ID | `run-{digits}` | `run-4491` |
| Branch | `branch-{descriptor}` | `branch-primary` |
| URL | Replace domain with `*.example.invalid`, path segments with pseudonyms | |
| User | `user-{letters}` | `user-QR` |
| IP address | `10.0.{octet}.{octet}` | `10.0.42.7` |
| Hostname | `host-{nato}-{digits}` | `host-delta-01` |
| Subscription/Account | `sub-{hex}` | `sub-a3f9` |
| Resource group | `rg-{nato}-{hex}` | `rg-echo-5b` |
| Generic ID | `id-{hex}` | `id-b7c2` |
| Vendor/author in logs | `[vendor]` | |

Use the same pseudonym every time the same real value appears.
Never reuse a pseudonym for a different real value.

## Step 6 — Write output files

### File 1: `output/extracted-<content_type_slug>.{format}`

The fully redacted extraction. Apply pseudonyms everywhere.
Remove any text that would re-identify the source.

- **JSON** (default): Pretty-printed with 2-space indent.
- **Markdown**: Structured with headings, tables, and code blocks.
- **YAML**: Standard YAML formatting.

Use a slugified `content_type` for the filename
(e.g., `extracted-cicd-pipeline.json`, `extracted-monitoring-dashboard.json`).

### File 2: `output/decode-key.json`

The decode key (always JSON regardless of output format):

```json
{
  "_metadata": {
    "purpose": "PII decode key — maps pseudonyms back to real identifiable values",
    "created": "<today's date>",
    "source_image": "<original filename>",
    "content_type": "<detected content type>",
    "tags_used": ["<tag1>", "<tag2>"],
    "output_format": "<format>"
  },
  "mappings": {
    "<category>": { "<real_value>": "<pseudonym>" }
  }
}
```

Only include mapping categories that have entries.

## Rules

1. The extracted file must stand alone — a reader must fully understand the
   content without the decode key.
2. The decode key must be sufficient to fully reverse every substitution.
3. Generic platform/technology names (Azure DevOps, GitHub Actions, Git,
   Docker, Kubernetes, Grafana, etc.) are **not** PII — keep them as-is.
4. Standard UI labels, step names, and metric names are **not** PII —
   keep them as-is.
5. If an identifiable name appears inside any text value, replace it there too.
6. Never embed real values in the redacted file.
7. Confirm both files exist in `output/` before telling the user they're ready.
