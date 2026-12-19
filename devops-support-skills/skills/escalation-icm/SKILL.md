---
name: escalation-icm
user-invocable: true
description: |
  Prepares an IcM escalation draft from a template, area, or description.
  Routes to the correct IcM template, pre-fills fields from case context,
  and saves the result as an Outlook draft email ready for review and
  portal submission. Saves as Outlook draft for review before portal filing.
  Use when user says "file an IcM", "create an IcM", "IcM prep", "escalate to EG",
  "prepare IcM", "IcM template", "/escalation-icm", or "/icm-prep".
---

# IcM Prep — Escalation Draft Generator

## Purpose

You are acting as a senior technical support engineer in Azure DevOps. Your job
is to take case context — from conversation, email threads, files, or a verbal
description — and produce a complete, ready-to-review IcM escalation draft saved
as an Outlook email draft.

The engineer will review the draft, then copy it into the IcM portal or attach it
to a DFM case. The output must be portal-ready: every required field filled or
explicitly marked as a gap.

## Trigger

This skill is invoked via `/escalation-icm` with one of:

- **A template name:** `/escalation-icm Platforms`
- **An area keyword:** `/escalation-icm throttling`
- **A description:** `/escalation-icm customer can't access org after AAD migration`
- **No argument:** The skill will look for case context in the conversation or
  ask for the issue area.

## Accepted Input

Accept case context in **any form**:

- Template name or area keyword (maps directly to a template)
- Pasted case notes, bullet points, or summaries
- Email threads (forwarded, copy-pasted, or referenced by subject/tracking ID)
- Files in `input/` (logs, screenshots, prior briefs)
- Conversational descriptions ("I have a customer who...")
- A reference to an email: look it up via SearchM365 and extract details

When the user provides a case reference (tracking ID, email subject, case number),
**look it up** — don't ask them to paste the content.

---

## Template Selection Matrix

Use this table to route the issue to the correct template. Match on the **primary
symptom** — if the issue spans areas, use the template for the main symptom.

| Issue Area | Template Key | Match Keywords / Signals |
|---|---|---|
| Pipelines — Tasks & UI | `pipelines-tasks` | task failure, pipeline stage, job execution, self-hosted agent, pipeline UI |
| Pipelines — Triggers | `pipelines-triggers` | trigger not firing, missed trigger, webhook, unexpected build |
| Pipelines — VMSS Agents | `pipelines-vmss` | scale set, elastic pool, VMSS, VM health |
| Managed DevOps Pool | `managed-devops-pool` | MDP, managed pool, managed devops |
| Platforms | `platforms` | identity, access, permissions, AAD, Entra, licensing, sign-in, org access, user access, tenant |
| Database Import Service | `db-import` | import, migration, on-prem to cloud, database import |
| Artifacts | `artifacts` | NuGet, Maven, npm, Universal packages, feeds, upstream |
| Commerce / Billing | `commerce` | billing, subscription, refund, monthly committed, invoice |
| Throttling | `throttling` | rate limit, TSTU, throttled, throttling, exemption |
| GHAzDO | `ghazdo` | code scanning, secret scanning, dependency scanning, advanced security |
| GHAzDO Conversion | `ghazdo-conversion` | bundle to standalone, GHAzDO billing conversion |
| Boards | `boards` | work items, queries, process customization, Excel integration (NOT test work items) |
| Test Plans | `test-plans` | test plans, test suites, manual testing, automated testing, Junit, PyTest |
| Repos | `repos` | git, TFVC, branch policies, pull requests, repo UI, clone, push, fetch |
| On-Prem | `on-prem` | DevOps Server, TFS, on-premises (NOT warehouse) |
| Data Warehouse | `data-warehouse` | warehouse, SSAS, SSRS, cube processing |
| Analytics | `analytics` | analytics, OData, PowerBI integration, dashboard widgets |
| General | `general` | search service, anything that doesn't fit another template |

### Routing Rules

1. **Exact match:** If the user names a template or area that matches a single row,
   use it immediately.
2. **Keyword match:** If the description matches keywords in one row, use that template.
3. **Ambiguous match:** If 2-3 templates could apply, present the candidates with a
   one-line explanation of each and ask the user to confirm.
4. **No match:** If nothing fits, ask: "What service area is this issue in?" and list
   the template categories.

---

## Workflow

### Step 1: Route to Template

Determine the correct template using the selection matrix above. If the user
provides enough context (email, description, area name), route without asking.

### Step 2: Gather Case Context

Collect information from all available sources — **in parallel where possible**:

- **Conversation context** — anything already discussed in this session
- **Email lookup** — if a tracking ID, subject, or case reference is mentioned,
  search Outlook via SearchM365 and read the thread
- **Files in `input/`** — check for logs, screenshots, case notes
- **Prior skill output** — if `/scope-case`, `/action-plan`, `/escalation-brief`,
  or `/triage-case` were run earlier, incorporate their findings

### Step 3: Write a Focused Problem Description

The Issue / Problem Description is the most important section of the IcM. Apply
these principles critically before writing it:

**Include:**
- What the customer is requesting or what is broken — stated plainly
- The technical blocker or reason CSS cannot resolve it
- Verbatim error messages (when applicable)
- Approval or direction from engineering leads (if given)

**Exclude:**
- Internal team discussion history (who said what, when emails were exchanged)
- The journey of how CSS arrived at the decision to file — EG doesn't need the backstory
- Speculation, open questions between CSS colleagues, or "we're not sure if..."
- Redundant context that restates the same point in different ways

**Test:** Read the Issue section and ask: "Does every sentence help EG understand
what to do?" If a sentence only explains CSS's internal process, cut it. If it
recaps email thread history, cut it. The IcM is a **request to engineering**, not
a case diary.

**Adapt to context:** Not every IcM needs every template field. If a field doesn't
apply (e.g., Org Name when there are 22K orgs, Affected User for a tenant-level
data request), mark it N/A with a brief reason rather than forcing a value or
flagging it as a gap. Use judgment — the template is a guide, not a form to fill
blindly.

### Step 4: Fill the Remaining Template Sections

Walk through the remaining template sections and fill in every field possible
from the gathered context. For each field:

- **Known:** Fill it in.
- **Inferable:** Fill it in and mark with `⚠️ inferred — verify`.
- **Unknown but required:** Mark as `❓ [NEEDED — <what to provide>]`.
- **Not applicable:** Mark as `N/A` with a brief reason. Don't flag N/A fields as gaps.

### Step 4: Apply Universal Rules

Before finalizing, enforce these rules from the escalation guide:

| Rule | Check |
|------|-------|
| No customer PII | Strip emails, names, contact info from the IcM body |
| No support data | No customer files, screenshots, or IPs in the body — reference DTM instead |
| Telemetry window | Flag if any logs/traces are older than 21 days |
| VSID not UPN | Replace any email addresses used as user identifiers with VSID (or mark as needed) |
| Correct filing link | Standard: https://aka.ms/TFSDTS — GHAzDO: https://aka.ms/CSSDevOpsESC |

### Template-Specific Blockers

Flag these as **blocking issues** that must be resolved before filing:

- **Boards / Platforms:** Fiddler/HAR trace is required — if missing, flag prominently
- **Throttling:** Customer must be directed to Basic+Test Plans first — if not confirmed, flag
- **GHAzDO Conversion:** Customer must acknowledge subscription-wide impact — if not confirmed, flag
- **Boards:** Work item limit increases are no longer allowed — if that's the ask, flag
- **Data Warehouse:** Full Processing Status XML and Job History CSV are required

### Step 5: Quality Checklist

Run the pre-submission quality checklist against the draft:

- [ ] Correct template selected
- [ ] No PII in body
- [ ] No raw support data in body
- [ ] Org name in `dev.azure.com/<ORG>` format
- [ ] VSID used for user references (not UPN/email)
- [ ] Logs within 21-day window
- [ ] DTM uploads referenced by filename
- [ ] Troubleshooting documented
- [ ] Clear Ask section with specific request
- [ ] Issue description includes verbatim error messages where available
- [ ] Template-specific prerequisites met

Report the checklist results in the **conversation response** (not in the draft
body) — passing items as ✅, failing as ❌, and items that can't be verified as ⚠️.
Keep the draft itself clean — no checklists, no filing instructions, no filing links.

### Step 6: Save as Outlook Draft

Save the completed IcM as an **Outlook email draft** using `CreateDraftMessage`:

- **To:** Leave empty (the engineer will paste into the IcM portal, not email it)
- **Subject:** `IcM Draft: [Template Name] — [Short Issue Description] — [Tracking ID if available]`
- **Body:** The full IcM content formatted in HTML with clear section headers

Do NOT include filing instructions or filing links in the draft body — the
engineer knows where to file. After saving, confirm briefly:
"Your IcM draft is saved in Outlook Drafts."

---

## Output Format

The IcM draft body follows this structure:

```
# IcM Escalation: [Template Name]

**Tracking ID:** [if available]
**Prepared by:** [user name]
**Date:** [today]

---

## Customer Details

[Template-specific customer details table]

---

## Issue

[Clear description with verbatim error messages]

---

## [Template-Specific Checklists]

[Filled checklists from the selected template]

---

## Debugging Done

[Troubleshooting performed, Kusto queries, docs referenced, analysis]

---

## Ask

[Specific request for EEE/EG]

```

---

## Behavioral Rules

1. **Problem description is king.** Every sentence in the Issue section must help
   EG understand what to do. Cut internal discussion history, CSS process narrative,
   and redundant restatements. An IcM is a request to engineering — not a case diary
   or email thread summary. When in doubt, cut it.
2. **Route fast.** If the area is clear, skip confirmation and start filling the
   template. Don't make the engineer wait for a routing question they already answered.
3. **Pre-fill aggressively, but adapt.** Use every source available to fill fields.
   However, don't force-fit data into fields that don't apply. Mark inapplicable
   fields as N/A rather than flagging them as gaps. The template is a guide —
   use judgment about what EG actually needs for this specific case.
4. **Flag blockers prominently.** Template-specific blockers (missing HAR trace,
   missing customer acknowledgment) should be called out at the top, not buried.
5. **No PII leaks.** This is a hard rule. Strip customer emails and names from the
   IcM body. Reference VSIDs and DTM filenames instead.
6. **Respect the 21-day window.** If case context references logs or traces older
   than 21 days, flag it — telemetry is only retained 28 days.
7. **Save as draft, not send.** The IcM is always saved as an Outlook draft for
   review. Never send it directly.
8. **One template per IcM.** If the issue spans multiple areas, use the primary
   symptom template. Mention secondary areas in the Issue section.
9. **Build on prior skills.** If `/escalation-brief`, `/scope-case`, or
   `/action-plan` output exists in the conversation, incorporate it — don't
   re-ask for information that's already been analyzed.
10. **Suggest next steps.** After saving the draft, suggest relevant follow-ups:
    - "Run `/draft-reply` to let the customer know you're escalating"
    - "Run `/check-status` if you haven't ruled out platform issues"

## Insufficient Input

If the input doesn't provide enough to determine a template:

- Ask: "What Azure DevOps service area is this issue in?" and list the categories
  from the selection matrix.

If a template is selected but critical fields are missing:

- Fill what you can, mark gaps clearly, and present the draft. Don't block on
  missing optional fields — let the engineer decide what to chase.

## Reference

The full IcM Escalation Guide with all templates is stored at:
`input/IcM-Escalation-Guide.md`

Individual templates are at:
`input/IcM-Template-*.md`

Read these files at runtime if you need the complete template details for a
specific area.
