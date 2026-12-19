---
name: skill-inspector
user-invocable: true
description: |
  Shows the workflow behind any skill — the step-by-step logic, decision
  points, and customization options. Helps users understand what a skill
  does before running it, and identifies where to make changes for their
  own team's process.
  Use when user says "show workflow for scope-case", "how does triage-case work",
  "explain the steps in action-plan", "what does draft-reply do step by step",
  "customize scope-case", "inspect skill", "/skill-inspector", or "/workflow".
---

# Skill Inspector

Show the user how any skill works — its steps, logic, decision points, and
where they can customize it.

## Input

The user provides:
- **A skill name** — e.g., `scope-case`, `triage-live`, `action-plan`
- **Or "all"** — show a workflow map of every skill and how they connect

If no skill name is given, show the full workflow map.

## How to Read a Skill's Workflow

1. Find the skill file at `.claude/skills/<skill-name>/SKILL.md`
   (check both the project skills directory and the user skills directory).
2. Parse the skill's workflow steps — look for `## Workflow`, `## Step`,
   numbered steps, or the logical flow described in the file.
3. Extract:
   - **Steps** — the ordered sequence of actions
   - **Decision points** — where the skill branches based on input or results
   - **Inputs** — what the skill needs to start
   - **Outputs** — what it produces
   - **Config dependencies** — which `team-config.json` values it reads
   - **Skill connections** — which other skills it routes to or builds on
   - **Customization points** — which parts are meant to be team-specific

## Output Format

### For a Single Skill

```markdown
## Workflow: /skill-name

**Purpose:** [one sentence]
**Input:** [what it needs]
**Output:** [what it produces]

### Steps

1. **[Step name]** — [what it does]
   - Reads: [data sources]
   - Produces: [intermediate output]
   - Decision: [if X → do Y, else → do Z]

2. **[Step name]** — [what it does]
   ...

### Flow Diagram

[Step 1] → [Step 2] → [Decision?]
                          ↓ yes       ↓ no
                     [Step 3a]    [Step 3b]
                          ↓           ↓
                     [Step 4] ←───────┘

### Config Dependencies

| Config key | Used in step | Purpose |
|---|---|---|
| `wiki.path` | Step 2 | Where to search for relevant articles |
| `service_health.urls` | Step 3 | Which status pages to check |

### Customization Points

| What | Where | How to change it |
|---|---|---|
| [Scoping questions per case] | Step 3 | Edit the "Rules for good scoping questions" section |
| [Product area patterns] | Step 3 | Update `product_areas` in team-config.json |
| [Output format] | Step 4 | Modify the "Output Format" section template |

### Connects To

- **Before this skill:** [skills that typically run first]
- **After this skill:** [skills that typically run next]
```

### For "All" — The Workflow Map

Show how all skills connect across the case lifecycle:

```markdown
## Skill Workflow Map

### Case Lifecycle

INTAKE ──→ INVESTIGATE ──→ PLAN ──→ COMMUNICATE ──→ RESOLVE ──→ CAPTURE

### Intake Skills
/scope-case ─────→ Scoping questions + gap analysis
/scoping-questions → Standard team questions from wiki
/check-status ───→ Service health snapshot
/case-summary ───→ Structured summary from raw notes

### Investigation Skills
/error-decoder ──→ Error code → troubleshooting guide
/log-analyzer ───→ Log file → root cause analysis
/pipeline-review → YAML/pipeline → issues + recommendations
/config-diff ────→ Two configs → risk-assessed diff
/extract-screenshot → Screenshot → structured data (PII stripped)

### Case Management Skills
/workflow-guide ─→ Orchestrator — routes to the right skill
/case-note ──────→ Compiles case note from all skill outputs
/case-summary ───→ Structured summary from raw notes
/close-case ─────→ Case closure email + Problem/Cause/Solution

### Planning Skills
/action-plan ────→ Investigation plan + customer kickoff email
/triage-case ────→ Gap analysis + next-action plan

### Communication Skills
/draft-reply ────→ Customer-ready email reply
/escalation-brief → Engineering-team-ready handoff document
/escalation-icm ─→ IcM draft, template routing, Outlook draft

### Resolution Skills
/repro-builder ──→ Minimal reproduction environment

### Capture Skills
/kb-draft ───────→ Solved issue → knowledge article
/runbook-generator → Fix procedure → team-ready runbook

### Team Triage Skills
/live-triage ────→ Live Teams-integrated triage session
/triage-report ──→ Management metrics from triage sessions

### Meta Skills
/wiki-search ────→ Search internal knowledge base
/skill-inspector → This skill — shows how any skill works
/setup ──────────→ First-run onboarding configuration
/skills-index ───→ Quick reference of all skills

### Common Paths

**New case:**
  /check-status → /scoping-questions → /scope-case → /action-plan → /draft-reply

**Customer replied with data:**
  /log-analyzer or /error-decoder → /action-plan → /draft-reply

**Case is stuck:**
  /triage-case → /check-status → /action-plan

**Ready to escalate:**
  /escalation-brief → /escalation-icm → /repro-builder

**Case resolved:**
  /draft-reply (resolution) → /close-case → /kb-draft or /runbook-generator

**Live team triage:**
  /live-triage → /triage-report

**Update case notes (anytime):**
  /case-note — merges all skill outputs into AMERs template
```

## Customization Guidance

When showing customization points, categorize them:

| Category | Example | How to change |
|---|---|---|
| **Config values** | Product areas, wiki path, status URLs | Run `/setup` or edit `team-config.json` |
| **Workflow steps** | Add/remove/reorder steps | Edit the skill's `SKILL.md` file |
| **Output format** | Change the markdown template | Edit the "Output Format" section in the skill |
| **Decision logic** | Change when to escalate vs. investigate | Edit the branching conditions in the skill |
| **Skill routing** | Change which skill runs after this one | Edit the "Connects To" or cross-reference sections |

When the user asks to customize a specific part, open the skill file and
walk them through the exact section to edit.

## Behavioral Rules

1. **Read the actual skill file.** Don't describe workflows from memory —
   read the SKILL.md and parse the real steps. Skills may have been customized.
2. **Show the flow visually.** Use ASCII flow diagrams for complex workflows.
   Keep them simple and readable.
3. **Highlight what's customizable.** The user is here because they want to
   understand or change something. Make customization points prominent.
4. **Don't overwhelm.** For a single skill, show its workflow concisely.
   For "all," show the map and let the user drill into specific skills.
5. **Offer to edit.** If the user identifies something they want to change,
   offer to make the edit right there — don't just tell them where to look.
