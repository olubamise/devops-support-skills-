::: template /.templates/PageHeader.md
Product: "Services",
Roles: "SE, SEE, EE"
:::

[[_TOC_]]

# Using Microsoft Cowork for Azure DevOps Support

Microsoft Cowork (built on Copilot) is the AI assistant used by the CSS DevOps support team. The team maintains a shared set of support skills that standardize workflows across case intake, triage, escalation, customer communication, and knowledge capture.

This guide covers how to install and configure the skills in your Cowork environment.

## Prerequisites

- Access to Microsoft Cowork in your Microsoft 365 environment

## Install Skills

Skill definitions live in the `devops-support-skills/skills/` folder in this wiki. Each skill is a single `SKILL.md` file inside a named folder.

### Option A: Install All Skills (Recommended)

1. Download every `SKILL.md` file from `devops-support-skills/skills/`
2. Upload them all into a Cowork session (drag and drop)
3. Tell Cowork:

> **Install all the skills I just uploaded**

Cowork saves each one to your personal skills directory. They persist across sessions — you only do this once.

### Option B: Install a Specific Skill

1. Open the skill in the wiki (e.g., `devops-support-skills/skills/scope-case/SKILL.md`)
2. Copy the full content of the file
3. Paste it into Cowork and say:

> **Save this as the /scope-case skill**

Repeat for each skill you want.

## Set Up Your Configuration

Launch Cowork and run:

```
/setup
```

This walks you through configuring:
- Team name and product areas
- Teams channel IDs for triage sessions
- SharePoint paths for wiki drafts
- Default session options

It creates `team-config.json` automatically. Most skills work without it, but triage and inbox skills need it.

## Set Up the Wiki Knowledge Base

Most skills read from `ingested-content.json` — the team's wiki content exported as a single JSON file. This is the same content maintained under the `Ingested-Content/` folder in this wiki.

Contact your team lead for the latest export. Upload it to a Cowork session and tell Cowork:

> **Save this as my wiki knowledge base**

See `devops-support-skills/data/DATA-SOURCES.md` for details on the file format and content areas.

## Templates

The `devops-support-skills/templates/` folder contains IcM escalation templates and the AMERs case notes template. When running `/icm-prep`, upload the relevant IcM template into your Cowork session.

## Verify

Run `/my-skills` in Cowork to confirm your skills are loaded. You should see all installed skills listed by category.

## Getting Started with Your First Case

Once installed, try these to get started:

1. **Run `/inbox-triage`** — scans your queue, prioritizes cases, and flags anything blocked, stale, or at SLA risk. Best way to start your day.
2. **Run `/scope-case`** — paste a case description and get targeted scoping questions pulled from the team wiki. The fastest path from "new case" to "right first questions."
3. **Run `/icm-prep`** — when you need to escalate, this drafts the IcM, routes to the correct template, and saves it as an Outlook draft.

Run `/my-skills` at any time to see everything available, or `/workflow` to be guided through the full case lifecycle step by step.

For a new case, the typical starting point is:
```
/scope-case
```
Paste the case description and Cowork generates targeted scoping questions, checking the wiki's scoping templates first.

## Updating Skills

When the team updates a skill in the wiki, repeat the install step for that skill. The new version replaces the old one.

## Contributing

See `devops-support-skills/docs/CONTRIBUTING.md` for how to add new skills or modify existing ones. Key points:

- Each skill is a single `SKILL.md` file inside a named folder under `skills/`
- Follow the naming convention: lowercase kebab-case (e.g., `my-new-skill`)
- Use an existing skill as a starting template
- Test locally before opening a PR
- Update `/my-skills` when adding a new skill

## Troubleshooting

| Issue | Resolution |
|-------|------------|
| `/my-skills` shows no skills | Re-upload and install the skill files |
| Skills cannot find wiki content | Upload `ingested-content.json` and ask Cowork to save it |
| `/setup` does not save config | Start a new Cowork session and re-run `/setup` |
| Skill references a missing template | Upload the template from `devops-support-skills/templates/` |
