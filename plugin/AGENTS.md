Load the incident.io `extensions` skill before doing anything in this directory —
including editing or writing skills. This is an incident.io plugin: the skills here
sync to incident.io and are followed by its agents in real incidents.

- **Editing or creating a skill under `skills/`**: load the incident.io
  `skill-authoring` skill first and follow it.
- Update the skills table and the connections table in `README.md` in the same
  change as any skill that adds a dependency.
- The Backstage attributes the skill names (`Repository`, `PagerDuty service ID`,
  `Slack channel`, `On-call emails`) come from the catalog importer config that
  syncs Backstage into incident.io. Change the skill and that config together.
