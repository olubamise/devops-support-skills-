# DevOps Support Skills

Shared Copilot skills for the CSS DevOps support team. These skills automate and standardize common support workflows — case intake, triage, escalation, customer communication, and knowledge capture.

## Quick Start

1. Clone the repo
2. Run the install script (see [docs/INSTALL.md](docs/INSTALL.md))
3. Launch Copilot and run `/setup` to configure your team defaults
4. Run `/my-skills` to see everything available

## Repo Structure

```
devops-support-skills/
├── skills/                          ← Copilot skill definitions (SKILL.md files)
│   ├── action-plan/
│   ├── case-note/
│   ├── case-summary/
│   ├── case-workflow/
│   ├── check-status/
│   ├── close-case/
│   ├── config-diff/
│   ├── draft-reply/
│   ├── error-decoder/
│   ├── escalation-brief/
│   ├── get-initial-scoping-questions/
│   ├── icm-prep/
│   ├── inbox-triage/
│   ├── kb-article-draft/
│   ├── log-analyzer/
│   ├── my-skills/
│   ├── pipeline-review/
│   ├── repro-builder/
│   ├── runbook-generator/
│   ├── scope-case/
│   ├── screenshot-extract/
│   ├── setup/
│   ├── triage-case/
│   ├── triage-live/
│   ├── triage-tracker/
│   ├── wiki-search/
│   └── workflow/
├── data/
│   ├── team-config.sample.json      ← Example team config (copy & customize)
│   └── DATA-SOURCES.md              ← How to set up wiki and knowledge files
├── templates/
│   ├── IcM-Escalation-Guide.md      ← IcM routing matrix and filing rules
│   ├── IcM-Template-EXAMPLE.md      ← Example IcM template structure
│   └── case-notes-template.md       ← AMERs Case Notes Template for DFM
├── docs/
│   ├── INSTALL.md                   ← Installation instructions
│   └── CONTRIBUTING.md              ← How to add/modify skills
├── .gitignore
└── README.md                        ← You are here
```

## What's Included

### Skills (27)

| Category | Skills |
|----------|--------|
| **Getting Started** | `/setup`, `/workflow`, `/my-skills` |
| **Inbox & Queue** | `/inbox-triage` |
| **Case Lifecycle** | `/case-workflow`, `/scope-case`, `/get-initial-scoping-questions`, `/check-status`, `/action-plan`, `/draft-reply`, `/triage-case`, `/icm-prep`, `/close-case` |
| **Analysis** | `/error-decoder`, `/log-analyzer`, `/pipeline-review`, `/config-diff` |
| **Knowledge** | `/case-note`, `/case-summary`, `/escalation-brief`, `/kb-article-draft`, `/runbook-generator`, `/repro-builder` |
| **Triage & Reporting** | `/triage-live`, `/triage-tracker` |
| **Data & Privacy** | `/screenshot-extract` |
| **Wiki** | `/wiki-search` |

### Data Sources

Skills depend on these data files (not committed — see [data/DATA-SOURCES.md](data/DATA-SOURCES.md)):

| File | Purpose | Required By |
|------|---------|-------------|
| `team-config.json` | Team name, channels, SharePoint paths, defaults | Most skills (created via `/setup`) |
| `ingested-content.json` | Wiki knowledge base (scoping questions, troubleshooting guides, known issues) | 14 skills including `/scope-case`, `/error-decoder`, `/wiki-search` |

### Templates

IcM escalation templates and the AMERs case notes template. These are referenced by `/icm-prep` and `/case-note`.

## Dependencies Between Skills

Skills reference each other as suggestions (e.g., `/case-workflow` routes you to `/scope-case` → `/action-plan` → `/draft-reply`). These are **soft dependencies** — every skill works independently. Install as many or as few as you need.

## License

Internal use only — Microsoft CSS DevOps team.
