---
name: inbox-triage
user-invocable: true
description: |
  Scans the inbox for support case emails, triages by priority, detects
  blocked and stale cases, surfaces SLA risks, and recommends next actions.
  Offers to generate triage requests for blocked cases. Designed for support
  engineers managing a case queue.
  Use when user says "triage my inbox", "prioritize my cases", "what cases
  need attention", "review my queue", "which cases are blocked",
  "inbox triage", or "/inbox-triage".
---

# Inbox Triage

Scan the inbox for support case activity, assess each case's urgency, and
present a prioritized action queue with concrete next steps.

## Configuration

Read `team-config.json` from the workspace root if it exists. Use:

- `team.product` for filtering case-related emails
- `wiki.*` for checking known issues against case symptoms
- `service_health.urls` for cross-referencing active incidents
- `contacts.manager` for escalation routing

If `team-config.json` does not exist, proceed with sensible defaults and
ask the user about their product/team context only if needed.

## Workflow

### Step 1 — Scan the Inbox

Search the inbox for support case emails. Use multiple search passes:

1. **Recent case activity** — emails from the last 48 hours related to
   support cases (look for case IDs, ticket numbers, "RE:" threads,
   customer replies, internal forwards)
2. **System notifications** — automated alerts from ticketing systems
   (IcM, ServiceNow, Azure DevOps work items, etc.)
3. **Internal escalation signals** — emails from managers, partner teams,
   or engineering with urgency markers (high importance, "urgent", "ASAP",
   "SLA", "breach", "escalation")

Collect all unique cases found. Deduplicate by case/ticket ID where possible.

### Step 2 — Assess Each Case

For every case found, evaluate these priority signals:

#### Severity & SLA Signals
| Signal | Weight | How to detect |
|---|---|---|
| **Explicit severity** | High | Sev1/Sev2/CritSit in subject or body |
| **SLA countdown** | High | Time-based keywords ("due by", "SLA", "breach"), dates approaching or past |
| **High importance flag** | Medium | Email importance = high |
| **Manager/skip-level involved** | Medium | Manager or above is on the thread |
| **Multiple follow-ups** | Medium | 3+ emails from the same customer in the thread |

#### Staleness Signals
| Signal | Weight | How to detect |
|---|---|---|
| **Customer waiting** | High | Customer's last reply has no engineer response |
| **Aging with no update** | Medium | No activity in 3+ business days |
| **Follow-up overdue** | Medium | Engineer promised a follow-up by a date that has passed |

#### Blocked Signals
| Signal | Weight | How to detect |
|---|---|---|
| **Waiting on engineering** | High | Escalation sent, no response from product team |
| **Waiting on customer data** | Medium | Engineer requested logs/info, customer hasn't replied |
| **Dependency on another team** | Medium | References to ICM, partner team, or external blocker |
| **Repeated back-and-forth** | Medium | 5+ exchanges without resolution progress |

#### Customer Sentiment Signals
| Signal | Weight | How to detect |
|---|---|---|
| **Frustration language** | High | "still broken", "been weeks", "unacceptable", "escalate", "manager" |
| **Executive involvement** | High | VP/director/CTO on the thread |
| **Positive resolution** | Low (deprioritize) | "thank you", "this works", "resolved" |

### Step 3 — Classify Priority

Assign each case to a priority tier:

| Tier | Criteria | Action expectation |
|---|---|---|
| **P0 — Act now** | Active SLA breach, CritSit, Sev1, or executive escalation | Respond within the hour |
| **P1 — Act today** | SLA at risk (within 24h), customer frustrated, stale 3+ days with customer waiting | Respond today |
| **P2 — Act this week** | Normal severity, customer replied, routine follow-up needed | Respond within 2 business days |
| **P3 — Monitor** | Waiting on customer, recently updated, low severity | Check back if no movement |
| **Resolved** | Customer confirmed fix, or case marked closed | Archive / close |

### Step 4 — Cross-Reference (Enhancements)

For P0 and P1 cases, automatically run these checks:

1. **Service health** — If `service_health.urls` are configured, check if
   any active incidents match the case symptoms. If a platform outage
   explains the issue, note it — this changes the action from "investigate"
   to "monitor + inform customer."

2. **Wiki known issues** — If the wiki is available, search for matching
   known issues or recent troubleshooting guides. Flag if a known
   solution exists that hasn't been applied.

3. **Duplicate detection** — Flag cases that appear to describe the same
   underlying issue (same error, same customer, same product area). Group
   them so the engineer handles them together.

### Step 5 — Present the Triage Queue

Output a prioritized view organized by tier:

```markdown
## Inbox Triage — [date] [time]

**Scanned:** [N] case-related emails | **Cases found:** [N]
**Needs attention:** [P0 count] critical, [P1 count] urgent, [P2 count] routine

---

### P0 — Act Now
| # | Case | Customer | Issue | Age | SLA Status | Signals | Next Action |
|---|------|----------|-------|-----|------------|---------|-------------|
| 1 | [msg_X] | [name] | [short description] | 3d | BREACHED | Sev1, exec on thread | Escalation brief → engineering |

**Recommended:** Run `/escalation-brief` for case #1 — SLA is already breached.

---

### P1 — Act Today
| # | Case | Customer | Issue | Age | SLA Status | Signals | Next Action |
|---|------|----------|-------|-----|------------|---------|-------------|
| 2 | [msg_Y] | [name] | [short description] | 5d | At risk (8h left) | Customer waiting, frustrated | Reply with status update |
| 3 | [msg_Z] | [name] | [short description] | 2d | OK | Blocked on engineering | Follow up with product team |

**Recommended:** Run `/draft-reply` for case #2. Case #3 is blocked — want me to generate a triage request?

---

### P2 — Act This Week
| # | Case | Customer | Issue | Age | SLA Status | Signals | Next Action |
|---|------|----------|-------|-----|------------|---------|-------------|
| 4 | [msg_A] | [name] | [short description] | 1d | OK | Customer replied with logs | Analyze logs |

---

### P3 — Monitor
| # | Case | Customer | Issue | Age | SLA Status | Signals | Next Action |
|---|------|----------|-------|-----|------------|---------|-------------|
| 5 | [msg_B] | [name] | [short description] | 4d | OK | Waiting on customer data | Check back Wed |

---

### Resolved (Ready to Close)
| # | Case | Customer | Resolution |
|---|------|----------|-----------|
| 6 | [msg_C] | [name] | Customer confirmed fix works |
```

### Step 6 — Offer Actions

After presenting the queue, offer contextual next actions:

1. **For P0/P1 cases:** Offer to run the most relevant skill immediately:
   - Blocked case → "Want me to generate a triage request?" → runs `/triage-case`
   - SLA at risk, no recent reply → "Want me to draft a status update?" → runs `/draft-reply`
   - Needs escalation → "Want me to prepare an escalation brief?" → runs `/escalation-brief`
   - Customer sent logs → "Want me to analyze those logs?" → runs `/log-analyzer`
   - Customer sent error → "Want me to decode that error?" → runs `/error-decoder`

2. **For blocked cases specifically:**
   - Offer to generate a structured triage request that captures:
     - What's known so far
     - What's blocking progress
     - What's needed to unblock
     - Urgency and SLA context
   - This feeds into `/triage-case` for a full gap analysis, or can be
     posted directly to a triage channel via `/live-triage`.

3. **Batch actions:**
   - "Want me to draft replies for all P1 cases?"
   - "Want me to check service health for all P0/P1 cases?"
   - "Want me to summarize all blocked cases for your standup?"

### Step 7 — Blocked Case Triage Request

When the user accepts the offer to generate a triage request for a blocked case,
produce a structured request:

```markdown
## Triage Request: [Case ID] — [Short Description]

**Priority:** [P0/P1/P2]
**Customer:** [name/org]
**Age:** [days since opened]
**SLA Status:** [OK / At risk / Breached] — [deadline if applicable]

### What We Know
- [Key facts from the case thread]

### What's Blocking Progress
- [Specific blocker: waiting on engineering, missing data, unclear repro, etc.]

### What's Needed to Unblock
- [ ] [Specific ask #1]
- [ ] [Specific ask #2]

### Timeline
- [Date] — Case opened
- [Date] — Last customer contact
- [Date] — Escalation sent (if applicable)
- [Date] — Last internal activity

### Urgency
[Why this needs attention now — SLA context, customer sentiment, business impact]
```

Then offer:
- "Want me to post this to your triage channel?" → uses Teams posting
- "Want me to run a full triage analysis?" → runs `/triage-case`
- "Want me to email this to [manager]?" → drafts email to manager from config

## Behavioral Rules

1. **Scan broadly, present concisely.** Read through all relevant emails but
   show only the actionable summary. Don't dump raw email content.

2. **Err toward higher priority.** If signals are ambiguous, bump the case
   up one tier rather than down. Missing a P1 is worse than over-triaging a P2.

3. **Use context links.** Reference each email with its `[msg_X]` alias so
   the user can click through to the original thread.

4. **Don't fabricate case details.** Every fact in the triage queue must come
   from the actual email content. If you can't determine severity or SLA
   status from the emails, mark it as "Unknown" and flag the gap.

5. **Time-aware.** Use the current date/time to calculate case age, SLA
   countdown, and staleness. "3 business days" means excluding weekends.

6. **Respect resolved cases.** If a case has a clear resolution confirmation,
   move it to Resolved even if it was recently active. Don't create work
   where none exists.

7. **Incremental updates.** If the user runs `/inbox-triage` again in the
   same session, show what changed since the last triage — new cases,
   priority changes, resolved cases.

8. **Connect the dots.** If two emails from different customers describe
   the same symptoms, group them and note the pattern — this could indicate
   a platform issue worth checking via `/check-status`.

## Customization Points

| What | Where to change | How |
|---|---|---|
| Priority tier criteria | Step 3 table | Adjust signal weights and thresholds |
| Staleness threshold | Step 2 "Staleness Signals" | Change "3+ business days" to your team's norm |
| SLA windows | Step 3 tier definitions | Adjust time thresholds per severity |
| Search scope | Step 1 search passes | Add/remove email search patterns |
| Cross-reference sources | Step 4 | Enable/disable wiki, health checks, duplicate detection |
| Triage request template | Step 7 | Modify the structured request format |
| Batch action offers | Step 6 point 3 | Add/remove batch operation options |

## Skill Cross-References

- `/triage-case` — Full structured triage for a blocked case
- `/live-triage` — Post triage request to a Teams channel
- `/draft-reply` — Quick customer status update
- `/escalation-brief` — Engineering handoff document
- `/log-analyzer` — Analyze customer-provided logs
- `/error-decoder` — Decode error codes from case emails
- `/check-status` — Service health cross-reference
