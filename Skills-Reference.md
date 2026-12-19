::: template /.templates/PageHeader.md
Product: "Services",
Roles: "SE, SEE, EE"
:::

[[_TOC_]]

# Cowork Support Skills Reference

Cowork Support Skills are a set of 27 shared Copilot skills for the CSS DevOps support team. They automate and standardize common support workflows — case intake, triage, escalation, customer communication, and knowledge capture — inside Microsoft Cowork (built on Copilot).

Each skill is invoked by typing its command (e.g., `/scope-case`) in a Cowork session. Skills can be used independently or chained together through the case lifecycle.

## How Skills Connect to the Wiki

Many skills read from the team's `ingested-content.json` knowledge base — the same content under this wiki's `Ingested-Content/` folder. When you run `/scope-case`, for example, it searches the wiki's scoping templates for the relevant product area before generating questions. This means the scoping questions, troubleshooting guides, and known issues maintained in this wiki are the primary knowledge source for the skills.

**Source priority for all skills:** Wiki content > prior case context > general knowledge.

## Case Lifecycle

Skills are organized around the support case lifecycle:

```
INTAKE → INVESTIGATE → PLAN → COMMUNICATE → RESOLVE → CAPTURE
```

## Skills by Category

### Setup & Meta

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/setup` | Configures skills for your team (team-config.json) | First time setup, or updating team settings |
| `/skills-index` | Shows this reference table | Find the right skill fast |
| `/skill-inspector` | Shows step-by-step logic behind any skill | Understand or customize a skill before running it |

### Intake & Scoping

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/inbox-triage` | Scans inbox, prioritizes cases, flags blocked/stale/SLA-at-risk | Start of day — "what needs attention?" |
| `/scope-case` | Generates targeted scoping questions from case details | New case — need the right first questions |
| `/scoping-questions` | Pulls team-standard scoping questions from the wiki | Need the agreed template questions for a product area |
| `/check-status` | Checks Azure DevOps / Azure service health | Rule out platform issues before deep troubleshooting |

### Case Management

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/workflow-guide` | Guides you through the full case lifecycle, routes to skills | "I have a new case" / "What do I do next?" |
| `/case-note` | Compiles a complete case note from template + skill outputs | Update DFM case notes — merges all skill findings automatically |
| `/case-summary` | Structured summary from messy inputs (emails, chats, notes) | Organize case context for handoff or review |
| `/close-case` | Drafts a case-closure email with Problem/Cause/Solution | Case resolved — ready to close and request feedback |

### Investigation & Analysis

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/error-decoder` | Decodes error codes/messages into troubleshooting guides | Have an error code or message to look up |
| `/log-analyzer` | Parses CI/CD logs with root cause analysis | Have build/deployment logs to analyze |
| `/pipeline-review` | Reviews pipeline YAML/config for issues | Need to review pipeline configuration |
| `/config-diff` | Compares two config files with risk assessment | Need to diff configurations side by side |
| `/extract-screenshot` | Extracts structured data from screenshots, strips PII | Have a screenshot to parse into usable data |

### Action & Communication

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/action-plan` | Builds investigation plan + customer kickoff email | Ready to plan the investigation and contact the customer |
| `/draft-reply` | Writes a professional customer email reply | Need to respond to the customer |

### Escalation

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/triage-case` | Structured re-triage with gap analysis and next-action plan | Case is stuck — need fresh analysis |
| `/escalation-brief` | Engineering-team-ready escalation document | Need to escalate to product engineering |
| `/escalation-icm` | Prepares IcM draft, routes to correct template, saves as Outlook draft | Ready to file an IcM |

### Team Triage

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/live-triage` | Runs a live Teams-integrated triage session | Running a triage with the team in a channel |
| `/triage-report` | Management reporting — metrics, trends, weekly digests | Need triage stats or summaries for leadership |

### Knowledge Capture

| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/kb-draft` | Turns a solved issue into a KB article | Issue resolved — worth sharing with the team |
| `/runbook-generator` | Creates step-by-step runbooks from fixes | Repeatable fix — needs a team-ready procedure |
| `/repro-builder` | Generates minimal reproduction environments | Need to reproduce the issue locally |
| `/wiki-search` | Searches the internal team wiki | Need to find a specific article or reference |

## Typical Workflow Example

1. Start of day: run `/inbox-triage` to see what needs attention
2. Pick a case: run `/scope-case` with the case description to generate scoping questions
3. Customer replies with data: run `/error-decoder` or `/log-analyzer` on the provided info
4. Build a plan: run `/action-plan` to create the investigation plan and kickoff email
5. Respond: run `/draft-reply` to write the customer response
6. If stuck: run `/triage-case` for fresh analysis, `/escalation-brief` if escalation is needed
7. Case resolved: run `/close-case` for the closure email, `/kb-draft` to capture knowledge
8. At any point: run `/case-note` to compile a complete case note from all skill outputs

## Data Sources

Skills depend on these data files:

| File | Purpose | How to get it |
|------|---------|---------------|
| `team-config.json` | Team name, channels, SharePoint paths, defaults | Run `/setup` — it creates this automatically |
| `ingested-content.json` | Wiki knowledge base (scoping, troubleshooting, known issues) | Contact your team lead for the latest export |

## Skill Definitions

The skill source files (`SKILL.md`) are maintained in the `devops-support-skills/` folder at the root of this repository. See `/devops-support-skills/docs/CONTRIBUTING.md` for how to add or modify skills.
