# Contributing

## How Skills Work

Each skill is a single Markdown file (`SKILL.md`) inside a named folder. The file defines:

- **Frontmatter** — name, description, whether it's user-invocable
- **Purpose** — what the skill does
- **Trigger** — what phrases activate it
- **Workflow** — step-by-step logic
- **Output format** — what the skill produces
- **Behavioral rules** — guardrails and edge cases

## Making Changes

### Editing an Existing Skill

1. Create a branch: `git checkout -b improve-scope-case`
2. Edit the `SKILL.md` in the relevant folder
3. Test it locally: copy the updated file to `/mnt/user-config/.claude/skills/<skill>/SKILL.md` and run it in Copilot
4. Open a PR with:
   - What you changed and why
   - How you tested it
   - Example output (before/after if applicable)
5. Get a teammate to review before merging

### Adding a New Skill

1. Create a branch: `git checkout -b add-new-skill`
2. Create a new folder under `skills/`: `skills/<skill-name>/SKILL.md`
3. Follow the naming convention: lowercase kebab-case (e.g., `my-new-skill`)
4. Use the structure from an existing skill as a starting point
5. Update `skills/skills-index/SKILL.md` to include the new skill in the reference table
6. Test locally, then open a PR

### Updating Templates

1. Templates live in `templates/`
2. IcM templates follow the `IcM-Template-<area>.md` naming pattern
3. Update the routing matrix in `templates/IcM-Escalation-Guide.md` if adding a new area

## Skill Structure Reference

```markdown
---
name: skill-name
user-invocable: true
description: |
  Brief description of what the skill does.
  Use when user says "trigger phrase 1", "trigger phrase 2", or "/skill-name".
---

# Skill Title

## Purpose
What the skill does and who it's for.

## Trigger
How the skill is invoked and what input it accepts.

## Workflow
Step-by-step logic the skill follows.

## Output Format
What the skill produces.

## Behavioral Rules
1. Rule one.
2. Rule two.
```

## Review Checklist

When reviewing a skill PR, check:

- [ ] Frontmatter is complete (name, description, user-invocable)
- [ ] Trigger phrases are clear and don't overlap with existing skills
- [ ] Workflow steps are specific enough for Copilot to follow reliably
- [ ] Output format is defined
- [ ] Behavioral rules handle edge cases (missing input, ambiguous context)
- [ ] No hardcoded personal data (channel IDs, email addresses)
- [ ] Cross-skill references use `/skill-name` format
- [ ] Tested locally with at least one realistic scenario

## Conventions

- **Folder names:** lowercase kebab-case (`scope-case`, `kb-article-draft`)
- **One file per skill:** Each folder contains exactly `SKILL.md`
- **Soft dependencies:** Skills can suggest other skills but must work independently
- **Config references:** Use `team-config.json` for team-specific values — never hardcode
