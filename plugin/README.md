# backstage

How incident.io's agents read the Backstage software catalog. Backstage is the
source of truth for services, owners and dependencies; the catalog importer syncs it
into incident.io, and the skill here reads it from there.

Register it in incident.io under the name `backstage`.

## Skills

| Skill | What it does |
|---|---|
| [`backstage-catalog`](./skills/backstage-catalog/SKILL.md) | Who owns a component and how to page them, how the Backstage record lines up with ServiceNow, GitHub and PagerDuty, and catalog drift as post-incident follow-ups. |

## Connections

| Connection | Used by | In incident.io | In a coding agent |
|---|---|---|---|
| **incident.io catalog**: `catalog_entry_list`, `catalog_entry_show` on the Backstage Component, Group, System, Domain, Resource and User types | `backstage-catalog` | The agent's catalog tools. The types are created and kept current by the catalog importer's Backstage template, run against Backstage's `/api/catalog/entities/by-query`. Prerequisite: without catalog read access in the session, the skill reports every Backstage fact as unchecked | The incident.io MCP server |
| **ServiceNow** (`get_ci`, `get_ci_owner`) | `backstage-catalog` (cross-reference, optional) | The ServiceNow MCP connector under Nexus → Extensions. Without it, the skill falls back to the synced ServiceNow Ci and ServiceNow Service catalog types | Not wired up |
| **GitHub** | `backstage-catalog` (via the Component's `Repository` attribute) | The GitHub integration, which syncs the GitHub Repository catalog type | Not needed |

## Catalog attributes this plugin depends on

Beyond the importer template's defaults, the importer config adds these, from
Backstage annotations:

| Attribute | Type | Backstage annotation |
|---|---|---|
| Backstage Component → `Repository` | GitHub Repository | `github.com/project-slug` |
| Backstage Component → `PagerDuty service ID` | String | `pagerduty.com/service-id` |
| Backstage Group → `Slack channel` | String | `incident.io/slack-channel` |
| Backstage Group → `On-call emails` | String (array) | `incident.io/oncall-emails`, comma-separated |
