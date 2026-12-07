---
name: backstage-catalog
description: >-
  Read the Backstage software catalog as it is synced into incident.io: who
  owns a component, system or resource, how to reach that team, and how the
  Backstage record lines up with the other systems of record (the ServiceNow
  CMDB, the GitHub repository, a legacy PagerDuty service). Use whenever an
  incident, question or post-incident review names a Backstage component,
  group or system, a "default/<name>" entity reference, or asks whether the
  catalog's ownership and dependencies were right.
metadata:
  incident-io-plugin-version: "mcp"
---

# Backstage catalog

Backstage is the engineering organisation's source of truth for what services
exist, who owns them and what they depend on. Every entity is imported into
the incident.io catalog by the catalog importer, so you read Backstage
*through incident.io*, not by calling Backstage. That has one consequence
that shapes everything below: **the incident.io copy is only as fresh as the
last import, and a fix to a Backstage fact is made in Backstage, never in
incident.io.** The importer owns these types, so they can't be edited in the
incident.io dashboard. Escalation paths on a group are the one exception;
they are set in incident.io.

This skill covers reading ownership, contacts and cross-references, and
spotting where the catalog is wrong. What a system *is* and how it's built
is the `architecture` skill's job. Change records, outages and known errors
in ServiceNow are the `servicenow-context` skill's.

## Vocabulary

| Backstage | incident.io catalog type | How entries are keyed |
|---|---|---|
| Component (a service, website or library) | **Backstage Component** (`Custom["BackstageComponent"]`) | External ID `<namespace>/<name>`, e.g. `default/msg-rate-limiter`. Aliases: the bare name and the lowercase external ID |
| Group (a team or business unit) | **Backstage Group** (`Custom["BackstageGroup"]`) | Same pattern, e.g. `default/messaging-platform-team`. The entry's display *name* is the profile name ("Messaging Platform"), not the ID |
| System | **Backstage System** | Same pattern |
| Domain | **Backstage Domain** | Same pattern |
| Resource (a database, cache or queue) | **Backstage Resource** | Same pattern, e.g. `default/redis-rate-limiter-cluster` |
| User | **Backstage User** | Same pattern; linked to an incident.io user only when the emails match |

Traps:

- **Look entries up by identifier, not by display name.** Pass `msg-rate-limiter`
  or `default/msg-rate-limiter` as `identifier`. A Group's display name
  ("Messaging Platform") differs from its ID (`messaging-platform-team`), so
  search by name only as a fallback, and say you did.
- **A Component's `Depends on` lists what *it* calls.** What calls *it* needs
  a reverse lookup (see "Common flows").
- **Resources sit in their own attribute.** A component's databases, caches
  and queues are in `Depends on resources`, not `Depends on`.

## Where each fact comes from

All of these are on the incident.io connection: `catalog_entry_list` (with
`identifier`, `search` or `attribute_filters`) and `catalog_entry_show`.

| You want | Read |
|---|---|
| The owning team | Backstage Component → `Owner` (a Backstage Group) |
| The product it belongs to | Component → `System`; System → `Domain` |
| What it calls | Component → `Depends on` and `Depends on resources` |
| What calls it | Reverse lookup: Backstage Component filtered on `depends_on` `one_of` the component |
| Everything a team owns | Backstage Component (and System, Domain) filtered on `owner` `one_of` the group |
| Who to page | Group → `Escalation paths` (set in incident.io). Then see "Reading the results" |
| The team's Slack channel and listed on-call people | Group → `Slack channel`, `On-call emails` (from Backstage annotations) |
| The team above | Group → `Parent` |
| The code | Component → `Repository` (a GitHub Repository entry) |
| A legacy PagerDuty mapping | Component → `PagerDuty service ID` |
| How mature it is | Component → `Lifecycle`, `Tags` |

Where the session has no catalog access (no `catalog_entry_list`, and no
catalog context attached to the incident), report every Backstage fact as
`unchecked — catalog not readable in this session`. Never fill one in from
the component's name or from general knowledge.

## Reading the results

- **Empty is a finding; a failed call is a gap.** An entry with no `Owner`
  means Backstage records no owner. Report it as a catalog gap, not as
  "unowned in reality". A lookup that errors means the question went
  unanswered: report it as `unchecked`.
- **An attribute missing from an entry means it's blank.** Entries only list
  the attributes that hold a value. A missing `Repository` means Backstage has
  no `github.com/project-slug` annotation for that component.
- **`Escalation paths` empty is common.** It means nobody has linked an
  escalation path to the group in incident.io. It doesn't mean the team has
  no on-call.
- **`On-call emails` and `Slack channel` are what Backstage says, not a live
  rota.** Present them as "listed in Backstage", never as "currently on
  call". Who is on call right now comes from an escalation path or schedule.
- **Backstage Users match incident.io users by email only.** A Backstage
  user with no linked incident.io user can't be paged or invited. Say so
  rather than naming them as someone who will respond.
- **A component tagged `newly-provisioned` was created recently through the
  service-request template.** Its description and dependencies may still be
  placeholders. Weigh them accordingly.

## Common flows

Each flow starts from what the incident already carries: the affected
component on the incident's custom fields or the alert, and any team already
assigned. Look up only what's missing. Calls that don't depend on each
other (the component, its reverse dependencies, its owner group) can be made
together.

### Who owns X, and who do we page?

1. Resolve the component: `catalog_entry_list(catalog_type_id:
   "Custom[\"BackstageComponent\"]", identifier: "<name>")`. If nothing
   matches, try `search: "<name>"` once, then stop and report that
   Backstage has no such component. *Done when* you have one entry, or a
   stated miss.
2. Read its `Owner`, and show the group with `catalog_entry_show`. *Done
   when* you have the group's escalation paths, Slack channel, on-call
   emails and parent, or know which are blank.
3. Decide who to page:
   - The group has escalation paths: that's the route. Name them.
   - It has none: say so plainly, and give the Slack channel and listed
     on-call emails as the fallback, labelled "from Backstage, not a live
     rota". If the `Parent` group has escalation paths, offer that as the
     escalation route and label it as the parent's.
   - Neither exists: say nobody can be paged from the catalog, and name the
     gap.

### Cross-reference X across systems of record

Backstage is one record among several. The aim is to show where they agree
and where they don't, with each fact attributed to its source.

- **Code:** the Component's `Repository`. Where it's blank, say Backstage
  doesn't link the code; don't guess a repository from the name.
- **ServiceNow CMDB:** where the session has the ServiceNow connection's
  `get_ci` and `get_ci_owner`, look up the component by its Backstage name.
  Where it doesn't, search the synced **ServiceNow Ci** and **ServiceNow
  Service** catalog types with `catalog_entry_list` and `search`. A component
  missing from the CMDB is itself a finding: ServiceNow can't attach changes
  or problems to it.
- **PagerDuty:** a `PagerDuty service ID` means a legacy PagerDuty service
  still maps to this component. Report the ID. incident.io can't see whether
  that service still pages anyone, so flag it as something to confirm or
  retire.
- **Compare owners.** When ServiceNow names a support group and Backstage
  names an owner, put them side by side. Never pick a winner silently. If
  they disagree, say which system the team treats as the source of truth for
  ownership (Backstage) and that the other needs correcting.

### Catalog drift in a post-incident review

After an incident, compare what Backstage claimed with what the incident
showed. Each mismatch is a follow-up, written as a change to the entity's
Backstage descriptor, because that's where the fix is made:

- **Owner**: the team that actually responded isn't the Backstage owner.
- **Dependencies**: the investigation found the component calling, or being
  called by, something its `Depends on` / `Depends on resources` doesn't
  list. Or a listed dependency turned out not to matter.
- **Contacts**: the owning group had no escalation path, or its listed
  on-call people had no incident.io account.
- **Cross-references**: no `Repository`, no ServiceNow CI, or a legacy
  `PagerDuty service ID` that nobody owns any more.
- **Placeholders**: a `newly-provisioned` component in the incident still
  carries a placeholder description or lifecycle.

Write each follow-up as: the entity reference (e.g.
`component:default/msg-rate-limiter`), the field, what it says now, what it
should say, and the evidence from the incident. If the incident showed no
drift, say that; don't invent follow-ups.

## What to report

End with these headings. A section you couldn't answer reads
`unchecked — <why>`, never left out:

- **Component**: entity reference, system, lifecycle.
- **Owner**: the Backstage group, and its parent.
- **Paging route**: escalation paths, or the labelled fallback and the gap.
- **Dependencies**: what it calls, and what calls it if you looked (say
  which you looked up).
- **Cross-references**: repository, ServiceNow CI and support group,
  PagerDuty service ID. Each with its source, and any disagreement.
- **Catalog gaps or drift**: each as a Backstage descriptor change, or
  "none found".

## What this skill doesn't do

- It doesn't change the catalog. Edits go to the entity's descriptor in
  Backstage and arrive in incident.io on the next import. Escalation paths
  are linked to a group in incident.io.
- It doesn't say who is on call right now. That comes from escalation paths
  and schedules.
- It doesn't explain how a system works or diagnose a failure. Use the
  `architecture` skill and the relevant runbook.
- A fact this skill can't find in the catalog isn't proof the fact doesn't
  exist. Say where you looked, and route the question to the owning team.
