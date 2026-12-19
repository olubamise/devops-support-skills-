---
name: setup
user-invocable: true
description: |
  First-run configuration for all support skills. Creates team-config.json
  with team info, product areas, channels, wiki paths, SharePoint details,
  and default session options. Re-run to update settings.
  Use when user says "setup", "configure", "set up my skills",
  "update my config", or "/setup".
---

# Setup Skill

Walk the user through configuring their support skills. Creates or updates
`/mnt/user-config/data/team-config.json` — a persistent file that all skills
read for team-specific defaults.

## When to Run

- **First time:** No `team-config.json` exists — run the full wizard.
- **Update:** File exists — show current values and ask what to change.

## Configuration Schema

```json
{
  "team": {
    "name": "CSS DevOps",
    "product": "Azure DevOps",
    "sub_areas": ["Pipelines", "Repos", "Boards", "Artifacts", "Test Plans", "AdminOps"],
    "manager": "stacygr@microsoft.com",
    "manager_name": "Stacy Gray"
  },
  "channels": {
    "triage_default": {
      "team_name": "CSS DevOps",
      "channel_name": "Pipelines-AMER",
      "team_id": "",
      "channel_id": ""
    },
    "management_reporting": {
      "team_name": "",
      "channel_name": "",
      "team_id": "",
      "channel_id": ""
    }
  },
  "wiki": {
    "path": "/mnt/user-config/data/ingested-content.json",
    "description": "Ingested wiki content for triage lookups"
  },
  "sharepoint": {
    "wiki_site": "Microsoft Support Wiki Community",
    "wiki_site_id": "site_2",
    "wiki_drive_id": "drive_2",
    "upload_path_pattern": "Wiki-Drafts/{Product-Area}/{Article-Name}.md"
  },
  "service_health": {
    "urls": [
      "https://status.dev.azure.com",
      "https://azure.status.microsoft"
    ],
    "product_keywords": ["Azure DevOps", "Pipelines"]
  },
  "defaults": {
    "post_to_teams": true,
    "auto_generate_docs": true,
    "auto_upload_to_sharepoint": true,
    "triage_confidence_threshold": "medium"
  },
  "contacts": {
    "manager": "stacygr@microsoft.com",
    "escalation_aliases": []
  },
  "updated_at": "2026-04-14T16:34:00-05:00",
  "updated_by": "tdevere@microsoft.com"
}
```

## Setup Wizard Flow

### Step 1 — Detect Existing Config

1. Check if `/mnt/user-config/data/team-config.json` exists.
2. If it exists, read it and show a summary of current settings.
   Ask: "Want to update anything, or start fresh?"
3. If it doesn't exist, start the full wizard.

### Step 2 — Team Info

Ask the user (or pre-fill from their profile if available):

- **Team name** — e.g., "CSS DevOps"
- **Product** — e.g., "Azure DevOps"
- **Sub-areas** — the product areas they support (used for routing and
  reporting). Suggest common ones and let them add/remove.

Pre-fill from user profile:
- Manager name and email (from system context)

### Step 3 — Channels

Ask which Teams channels they use for:

- **Triage channel** — where `/live-triage` posts findings by default.
  If they provide a channel name, resolve the team_id and channel_id
  using `ListTeams` + `ListChannels`.
- **Management reporting channel** — where `/triage-report` weekly digests
  go. Optional.

### Step 4 — Wiki & SharePoint

Ask about:

- **Wiki source** — where is the ingested wiki content? Default:
  `/mnt/user-config/data/ingested-content.json`. If they have it elsewhere, update the path.
- **SharePoint wiki site** — where KB article drafts get uploaded.
  Default: Microsoft Support Wiki Community (site_2, drive_2).
  If they use a different site, ask for the site name and resolve IDs.

### Step 5 — Service Health

Pre-fill with Azure DevOps defaults:
- Status URLs: `https://status.dev.azure.com`, `https://azure.status.microsoft`
- Product keywords: "Azure DevOps", "Pipelines"

Ask if they need to add other service health URLs (e.g., for Azure services
their customers depend on).

### Step 6 — Default Options

Ask about default behavior preferences:

| Option | Default | Description |
|--------|---------|-------------|
| `post_to_teams` | `true` | Automatically post triage findings to Teams? |
| `auto_generate_docs` | `true` | Auto-generate KB articles for wiki gaps? |
| `auto_upload_to_sharepoint` | `true` | Auto-upload generated docs to SharePoint? |

### Step 7 — Save & Confirm

1. Create `/mnt/user-config/data/` directory if it doesn't exist.
2. Write `team-config.json` with all collected values.
3. Show a summary of what was configured.
4. Confirm: "Setup complete! Your skills are now configured for [team name]."

## Update Flow

When re-running `/setup` with an existing config:

1. Show current config as a readable summary.
2. Ask what section to update (Team, Channels, Wiki, SharePoint, Health,
   Defaults — or "all" to re-run the full wizard).
3. Walk through only the selected section.
4. Merge changes into the existing config (don't overwrite unchanged sections).
5. Update `updated_at` and `updated_by`.

## How Other Skills Read Config

Skills should read `/mnt/user-config/data/team-config.json` at the start
of execution. If the file doesn't exist, proceed with sensible defaults
and suggest running `/setup`.

Common patterns:
- `config.team.sub_areas` — for product area routing and reporting
- `config.channels.triage_default` — for where to post triage findings
- `config.wiki.path` — for where to search the wiki
- `config.sharepoint.*` — for where to upload generated content
- `config.defaults.post_to_teams` — for auto-post behavior
- `config.contacts.manager` — for escalation routing

## Behavioral Rules

1. **Pre-fill what you can.** Use the user's profile (name, email, manager,
   team) to pre-populate fields. Don't ask for information you already have.
2. **Keep it fast.** Most users want to get through setup quickly. Use
   sensible defaults and only ask when the default might be wrong.
3. **Resolve IDs.** When the user provides a channel name, resolve the
   team_id and channel_id immediately so skills don't have to look them up
   every time.
4. **Validate.** After saving, read the file back to confirm it was written
   correctly.
5. **Idempotent.** Running `/setup` multiple times should never break
   anything. Always merge, never blindly overwrite.
