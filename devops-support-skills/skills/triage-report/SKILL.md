---
name: triage-report
user-invocable: true
description: |
  Management reporting for triage sessions. Reads the triage session log and
  generates summaries with metrics: case counts, outcomes, duration, participation,
  product area breakdowns, and weekly digests. Can post summaries to a Teams
  channel or email to management.
  Use when user says "triage report", "triage metrics", "weekly triage summary",
  "how many triages", "triage stats", "management report", "/triage-report",
  or "/triage-tracker".
---

# Triage Tracker Skill

You are generating management reports from triage session data. Your job is to
read the session log and produce clear, actionable summaries that help managers
understand triage volume, efficiency, and outcomes.

## Data Source

Triage sessions are logged at `/mnt/user-config/data/triage-sessions.json` — a
persistent JSON array that survives across Cowork sessions. Each entry represents
a completed `/live-triage` session. See the `/live-triage` skill for the full
entry structure.

If the file doesn't exist or is empty, report that no triage sessions have
been recorded yet and suggest running `/live-triage` to start.

## Report Types

### On-Demand Summary (default)

When the user says "triage report" or "/triage-report" without specifying
a time range, show the last 7 days:

```markdown
## Triage Report — Last 7 Days

**Period:** [start date] to [end date]

### Volume
- **Total sessions:** [count]
- **Average per day:** [count]
- **Busiest day:** [day] ([count] sessions)

### Outcomes
| Outcome | Count | % |
|---------|-------|---|
| Resolved | X | X% |
| Escalated | X | X% |
| Needs follow-up | X | X% |
| Deferred | X | X% |
| Abandoned | X | X% |

### Efficiency
- **Average duration:** [X] minutes
- **Fastest triage:** [X] min ([session-id])
- **Longest triage:** [X] min ([session-id])
- **Average updates per session:** [X]

### Product Areas
| Area | Sessions | Resolved | Escalated |
|------|----------|----------|-----------|
| Pipelines | X | X | X |
| Repos | X | X | X |
| ... | ... | ... | ... |

### Participation
| Person | Sessions | Triggers | Updates |
|--------|----------|----------|---------|
| [name] | X | X | X |
| ... | ... | ... | ... |

### Confidence Distribution
| Level | Count | % |
|-------|-------|---|
| High | X | X% |
| Medium | X | X% |
| Low | X | X% |

### Wiki Usage
- **Sessions using wiki:** [X] / [total] ([%])
- **Most referenced articles:** [top 3 with counts]

### Service Health Correlation
- **Sessions with active incidents:** [X] / [total]
- **Sessions where incident explained symptoms:** [X]

### Knowledge & Learning
- **Sessions producing docs:** [X] / [total] ([%])
- **Docs created:** [total count] ([breakdown by type: KB articles, troubleshooting guides, etc.])
- **Feedback items raised:** [total count] ([breakdown by type: process, product, wiki, tooling])
- **Feedback shared:** [X] / [total items] ([%] shared vs. captured only)
- **Reusable patterns captured:** [count]
- **Top learnings:** [top 3 most impactful learning notes]

### Trends
[Compare to prior 7-day period if data exists: volume up/down, resolution
rate change, average duration change, doc creation rate change]
```

### Weekly Digest

When the user asks for a "weekly summary" or this is triggered by a scheduled
prompt:

Produce a condensed version suitable for posting to a management Teams channel
or sending via email:

```markdown
## Weekly Triage Digest — Week of [date]

**[X] cases triaged** | **[X]% resolved** | **Avg [X] min/session**

**Top areas:** [top 3 areas with counts]
**Escalations:** [count] ([list brief descriptions])
**Unresolved:** [count] still needing follow-up

**Knowledge:** [X] docs created | [X] feedback items shared | [X] reusable patterns captured

**Highlights:**
- [1-2 notable patterns or outcomes]

**Action needed:**
- [Any items requiring management attention]
```

### Custom Time Range

When the user specifies a date range ("last month", "since March 1", "Q1"):

Generate the same full report but filtered to the specified period. Include
period-over-period comparison if prior data exists.

### Individual Session Detail

When the user asks about a specific session by case ID ("show me triage
2604090040007003", "what happened with case 2604090040007003"):

Pull the specific session from the log by matching `case_id` or `session_id`
and display all fields in a readable format, including the full action items
list, gaps, and any content generated.

## Calculations

All metrics are computed from the session log. Never estimate or approximate —
use exact counts from the data.

- **Resolution rate:** `resolved / total * 100`
- **Average duration:** `sum(duration_minutes) / total`
- **Participation:** count distinct participants across sessions
- **Wiki usage rate:** `sessions with non-empty wiki_articles_used / total`
- **Wiki gaps found:** count of unique gaps across sessions
- **Content generated:** count of articles auto-created from triage findings
- **Doc creation rate:** `sessions with docs_needed=true / total * 100`
- **Feedback rate:** `sessions with non-empty feedback_items / total * 100`
- **Feedback share rate:** `feedback items with shared_with != "none" / total feedback items * 100`
- **Learning capture rate:** `sessions with non-empty learning_notes / total * 100`
- **Reusable patterns:** count of unique patterns across sessions

## Output Delivery

### Inline (default)
Render the report as markdown in the conversation.

### Post to Teams
If the user says "post to Teams" or "share with management," use
`PostChannelMessage` to post the digest to the specified channel. Use the
condensed weekly digest format for Teams posts.

### Email
If the user says "email this to [person]" or "send to my manager," use the
email skill to send the report. Use the weekly digest format for emails.

### File
If the user says "save to file," write to `output/triage-report-[date].md`.

## Scheduled Weekly Digest

This skill can be triggered by a scheduled prompt to auto-generate and post
a weekly digest every Monday morning. The scheduled prompt should:

1. Read the session log
2. Generate the weekly digest for the prior 7 days
3. Post to the designated management channel
4. Optionally email to the manager (Stacy Gray)

## Behavioral Rules

1. **Data only.** Report exactly what the log says. Don't infer outcomes or
   estimate metrics. If the log is incomplete, say so.
2. **Highlight anomalies.** If there's a spike in volume, a drop in resolution
   rate, or a product area with many escalations, call it out.
3. **Actionable for managers.** The report should help a manager answer:
   - Are we keeping up with triage volume?
   - Which areas are generating the most cases?
   - Are cases getting resolved or stuck?
   - Who's participating in triage?
   - Is the team using wiki resources effectively?
4. **Privacy-aware.** Don't expose customer details in management reports.
   Use session IDs and product areas, not customer names or case specifics.
5. **Comparative when possible.** Always compare to prior period if data exists.
   Trends are more useful than raw numbers.
