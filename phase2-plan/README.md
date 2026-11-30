# Phase 2 — Remediation Plan

## Purpose

Plan remediation of the issues identified during discovery, with appropriate owner confirmation and care around recoverability, access and retained business information.

## Planned actions

| Area | Planned action | Quantity |
|---|---|---:|
| Teams | Archive | 4 |
| Teams | Delete | 5 |
| Teams | Keep | 3 |
| Guest accounts | Remove after owner confirmation | All 4 |
| Inactive-user mailboxes | Convert to shared and remove licence | 18 |
| Privileged access | Move Global Administrators to PIM-eligible | All 5 |

## Planning considerations recorded in the report

- Archived Teams are read-only afterwards, with their files remaining available.
- Deleting Teams also removes their associated SharePoint sites; the report states these can be restored for 30 days.
- Owner confirmation was required before guest accounts were removed.
- Sensitivity labels, group creation policy, 365-day expiration, access reviews and DLP were not included in the remediation plan for this cycle.

## Execution status

The actual results are documented in [Phase 3](../phase3-execution/README.md):
- Teams: all planned archive/delete/keep decisions were carried out (4 archived, 5 deleted, 3 retained).
- Guests: all 4 were removed.
- Mailboxes/licences: 17 of 18 completed; one remained outstanding.
- PIM: the planned move to eligible assignments was not completed because the tenant's state and usage did not allow the PIM tasks to run.

## Recommended planning controls for future work

For each future change, record approval, owner, affected scope, business justification, retention/recovery implications, implementation steps, validation criteria, rollback plan and evidence reference. Validate all assumptions with the relevant service owner before making changes.

## Phase 2 status

**Remediation plan documented.** The plan and the execution outcome must remain distinct; an item in the plan is not evidence that the item was completed.
