---
name: skills-index
user-invocable: true
description: |
  Quick reference of all available support skills, organized by
  workflow stage. Shows what each skill does and when to use it.
  Use when user says "what skills do I have", "show me my skills",
  "what can you do", "skill list", "help", "/skills-index", or "/my-skills".
---

# My Skills — Quick Reference

Show the user a concise index of all available support skills,
organized by workflow stage. Keep it scannable — the engineer should find the
right skill in under 10 seconds.

## Configuration

Read `team-config.json` to include the team name and product in the header.
If the config doesn't exist, show the table but note that `/setup` hasn't
been run yet.

## Output

Present this table:

```markdown
## Support Skills

### Setup & Meta
| Skill | What it does | When to use it |
|-------|-------------|----------------|
| `/setup` | Configures skills for your team (team-config.json) | First time setup, or updating team settings |
| `/skills-index` | This reference table | Find the right skill fast |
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
```

## Behavioral Rules

1. **Show, don't explain.** Present the table immediately. Don't add
   introductory paragraphs or lengthy descriptions.
2. **Highlight if asked.** If the user asks about a specific workflow (e.g.,
   "what do I use for escalations?"), bold the relevant row(s) and add a
   one-line recommendation after the table.
3. **Stay current.** If the user has custom skills not in this list, note
   them in a "Custom Skills" section at the bottom.
4. **Suggest `/workflow-guide`** if the user seems unsure where to start — it
   will guide them through the right sequence.
5. **Suggest `/setup`** if `team-config.json` is missing.
