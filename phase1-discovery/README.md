# Phase 1 — Discovery

## Purpose and environment

Group 3 assessed Christtech's live Microsoft 365 tenant between early November and 30 November 2026. The tenant had 239 user accounts before remediation. The discovery covered Microsoft Teams, SharePoint, Exchange Online and Microsoft Entra ID.

## Tools used

- Teams admin center
- SharePoint admin center
- Exchange admin center
- Microsoft 365 admin center
- Microsoft Entra admin center

## Discovery results

| Area | Finding | Notes |
|---|---:|---|
| Teams | 12 | All had owners; none were ownerless |
| SharePoint storage | 20.25 GB | Total used across sites |
| Guest users | 4 | B2B guests in Entra ID |
| App registrations | 0 | No custom app registrations in the tenant |
| Mailboxes | 104 | 18 belonged to users confirmed inactive |
| Global Administrators | 5 | Standing/permanent assignments |
| User accounts | 239 | Total before remediation |

The orphaned-Team check found no Teams without an owner, so no ownership cleanup was required.

## Findings requiring action

1. Review inactive Teams and determine whether to archive, delete or retain them.
2. Validate and remove guest access where no longer required.
3. Review inactive-user mailboxes and associated licences, following retention and business approval requirements.
4. Reduce standing privileged access through an appropriate PIM design; this action was planned but not completed in this project cycle.

## Evidence requirements

The report states that screenshots were not captured during execution. For a stronger evidence pack, obtain authorised exports or audit-log records for the discovery baseline and the resulting state. Record collection dates, scope and source. Do not invent or reconstruct exports as if they were captured during the audit.

Suggested evidence files, only when genuine and sanitised:
- `exports/teams.csv`
- `exports/guests.csv`
- `exports/mailboxes.csv`
- `exports/licences.csv`
- `exports/pim-role-assignments.csv`
- `exports/app-registrations.csv`

## Data handling

The assessment concerns a live tenant. Remove user names, email addresses, object IDs, tenant identifiers and other confidential details before adding any export to this private portfolio repository. Keep original evidence in the approved organisational evidence store.

## Phase 1 status

**Discovery completed and findings reported.** The inventory figures above are transcribed from the submitted project report. Underlying exports and screenshots have not been supplied in this repository.
