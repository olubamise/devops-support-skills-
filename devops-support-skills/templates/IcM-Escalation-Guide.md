# IcM Escalation Guide

This guide provides the routing matrix and universal rules for filing IcM escalations. Used by the `/escalation-icm` skill.

> **Note:** This is a placeholder. Replace this file with your team's actual IcM Escalation Guide, which contains the complete template routing matrix, field definitions, and quality checklists.

## Template Routing Matrix

| Issue Area | Template Key | Match Keywords |
|---|---|---|
| Pipelines — Tasks & UI | `pipelines-tasks` | task failure, pipeline stage, job execution, self-hosted agent, pipeline UI |
| Pipelines — Triggers | `pipelines-triggers` | trigger not firing, missed trigger, webhook, unexpected build |
| Pipelines — VMSS Agents | `pipelines-vmss` | scale set, elastic pool, VMSS, VM health |
| Managed DevOps Pool | `managed-devops-pool` | MDP, managed pool, managed devops |
| Platforms | `platforms` | identity, access, permissions, AAD, Entra, licensing, sign-in |
| Database Import Service | `db-import` | import, migration, on-prem to cloud, database import |
| Artifacts | `artifacts` | NuGet, Maven, npm, Universal packages, feeds |
| Commerce / Billing | `commerce` | billing, subscription, refund, invoice |
| Throttling | `throttling` | rate limit, TSTU, throttled, exemption |
| GHAzDO | `ghazdo` | code scanning, secret scanning, dependency scanning, advanced security |
| GHAzDO Conversion | `ghazdo-conversion` | bundle to standalone, GHAzDO billing conversion |
| Boards | `boards` | work items, queries, process customization |
| Test Plans | `test-plans` | test plans, test suites, manual testing |
| Repos | `repos` | git, TFVC, branch policies, pull requests |
| On-Prem | `on-prem` | DevOps Server, TFS, on-premises |
| Data Warehouse | `data-warehouse` | warehouse, SSAS, SSRS, cube processing |
| Analytics | `analytics` | analytics, OData, PowerBI integration |
| General | `general` | anything that doesn't fit another template |

## Universal Rules

- **No customer PII** in the IcM body — strip emails, names, contact info
- **No support data** in the body — reference DTM uploads by filename instead
- **Telemetry window** — flag if logs/traces are older than 21 days
- **VSID not UPN** — replace email addresses with VSIDs for user references
- **Filing links:**
  - Standard: https://aka.ms/TFSDTS
  - GHAzDO: https://aka.ms/CSSDevOpsESC

## Template-Specific Blockers

These must be resolved **before** filing:

| Template | Blocker |
|----------|---------|
| Boards / Platforms | Fiddler/HAR trace required |
| Throttling | Customer must be directed to Basic+Test Plans first |
| GHAzDO Conversion | Customer must acknowledge subscription-wide impact |
| Boards | Work item limit increases no longer allowed |
| Data Warehouse | Full Processing Status XML and Job History CSV required |

## Adding Your Templates

Create individual template files as `IcM-Template-<area>.md` in this folder. The `/escalation-icm` skill looks for files matching `IcM-Template-*.md` pattern. See `IcM-Template-EXAMPLE.md` for the expected structure.
