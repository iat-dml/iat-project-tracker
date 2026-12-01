# IAT project tracker

Files and instructions for a **Microsoft Power Automate** cloud flow that keeps each
IAT team's SharePoint list of research projects in sync with the organisation-wide
**ZALF Forschungsprojekte** list published by ZALF-FIS.

The flow copies a curated subset of columns for the team's projects into the team's own
list, so teams can add their own extra columns for monitoring and evaluation without
those columns ever being overwritten by the sync.

> **Now:** this flow fills the IAT MIS **Projects** register
> ([repoint-project-tracker.md](https://github.com/iat-dml/iat-mis/blob/main/docs/runbooks/repoint-project-tracker.md)).
> A team that wants its own project list with extra columns should take a **Team copy** of
> the MIS register, not a copy of the FIS list. That way it also gets the projects held only
> in the MIS. See ADR-0002 and
> [set-up-a-team-copy.md](https://github.com/iat-dml/iat-mis/blob/main/docs/runbooks/set-up-a-team-copy.md)
> in iat-mis.

## The two flows in Power Automate

There are two copies of the flow, one per site. Both read the FIS list *ZALF Forschungsprojekte*
and write into the MIS **Projects** register (`Lists/MisProjects`). Don't repoint one at the
other's site: each one only works with the site it was set up for.

| Flow name in Power Automate | Site | Purpose | In this repo |
|---|---|---|---|
| **IAT-project-tracker-update** | IAT-DML, `https://zalf365.sharepoint.com/teams/IAT-DML` | Dev: try out schema and flow changes here first | [flow/definition.json](flow/definition.json) |
| **IAT-Core PAP Project fetch** | IAT-core, `https://zalf365.sharepoint.com/teams/IAT-core` | Live MIS | not yet committed |

All three SharePoint actions after the source must point at the same site: *Get items: Destination*,
*Update item* and *Create item*. If *Get items: Destination* reads one site while *Update item*
writes to another, the flow updates whichever entry happens to have the same item ID, which is the
wrong project.

The Flow checker warns that *Get items: Destination* has no filter query. Ignore that warning:
the flow must read the whole register to match projects by PAP project ID
([repoint-project-tracker.md](https://github.com/iat-dml/iat-mis/blob/main/docs/runbooks/repoint-project-tracker.md),
step 4). Keep its pagination on, with a threshold of 5000.

## Getting started

**Read the setup guide first:** [IAT-project-tracker-setup-guide.qmd](IAT-project-tracker-setup-guide.qmd).
It walks through the configuration values, the destination-list columns to create, and
how to build the flow step by step in Power Automate.

## What's in this repo

| Path | What it is |
|------|------------|
| [IAT-project-tracker-setup-guide.qmd](IAT-project-tracker-setup-guide.qmd) | The full build-and-configure guide (source of truth). |
| [flow/definition.json](flow/definition.json) | Pretty-printed, diffable copy of the flow logic — read this to review changes. |
| [flow/exports/](flow/exports/) | Importable Power Automate `.zip` packages, one per exported version. |

## Working with the flow

- **To import the flow:** in Power Automate, use *My flows → Import → Import Package (Legacy)*
  and select the most recent `.zip` in [flow/exports/](flow/exports/).
- **To review what changed** between versions, compare `flow/definition.json` — the zip is a
  binary archive and won't diff, so the extracted, pretty-printed JSON is the readable record.

### Updating after you edit the flow

1. In Power Automate, export the flow as a package (Legacy) `.zip`.
2. Drop the new `.zip` into [flow/exports/](flow/exports/) (keep the date/time suffix so the
   history is clear — don't overwrite the old one).
3. Extract `Microsoft.Flow/flows/<id>/definition.json` from the new zip, pretty-print it, and
   overwrite [flow/definition.json](flow/definition.json) so the diff shows the real change.
4. Commit both files together with a message describing what changed in the flow.

## Help

For help with this flow or the setup, contact **Benjamin Black** directly:
[benjaminsamuel.black@zalf.de](mailto:benjaminsamuel.black@zalf.de).
