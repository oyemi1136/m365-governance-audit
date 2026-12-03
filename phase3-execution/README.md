# Phase 3 — Execution and Results

## Summary

Three of the four planned action groups were completed or substantially completed through the Microsoft 365 admin centers. The PIM privileged-access change was attempted but could not be run.

## Execution results

| Action | Admin center | Reported status |
|---|---|---|
| Archive 4 Teams | Teams admin center | Done |
| Delete 5 Teams and associated SharePoint sites | Teams admin center | Done |
| Remove 18 inactive users/accounts and licences | Exchange and Microsoft 365 admin centers | 17 done; 1 failed |
| Remove 4 guest users | Entra admin center | Done |
| Move 5 Global Administrators to PIM-eligible | Entra admin center (PIM) | Not completed |

## Outstanding items and limitations

- One inactive-user removal failed and remains outstanding. The source report identifies the affected account by name; that name is intentionally omitted from this portfolio documentation.
- The tenant's current state and usage did not allow the PIM tasks to run. All 5 Global Administrators therefore remain standing assignments.
- Screenshots were not taken during execution.
- The report states that the actions can still be verified from admin center audit logs and the current Teams, guest and mailbox lists.

## Before-and-after results

| Measure | Before | After |
|---|---:|---:|
| Active Teams | 12 | 3, plus 4 archived read-only |
| Guest accounts | 4 | 0 |
| Licensed inactive users | 18 | 1 outstanding |
| Inactive users removed | 0 | 17 |
| Standing Global Administrators | 5 | 5; PIM not applied |
| SharePoint storage used | 20.25 GB | 21.26 GB |

The report notes that SharePoint storage increased while tenant activity was still running.

## Cost impact

Estimated annual licence saving:

`17 licences × $7 per licence per month × 12 months = $1,428 per year`

This is approximately $119 per month. The calculation uses the $7 basic licence price stated in the report and is an estimate, not a verified invoice credit.

## Required follow-up

1. Resolve the one outstanding inactive-user removal using the approved leaver and retention process.
2. Revisit PIM and privileged role assignments when the tenant permits the required tasks. Validate the emergency-access design before implementation.
3. Confirm ownership and recovery requirements for deleted Teams and associated SharePoint sites before the 30-day restoration window closes.
4. Implement and test sensitivity labels, group creation restrictions, 365-day group expiration and quarterly guest access reviews.
5. Configure and validate the proposed Teams DLP policy and alert for new Global Administrator assignments.
6. For future changes, capture screenshots and export audit logs as evidence.

## Evidence and change log

The report confirms no execution screenshots were captured in this cycle. Use the change log for future or retrospective records only when supported by actual audit logs or administrative records. Do not create fictional timestamps, approvals or evidence.

## Phase 3 status

**Core cleanup actions completed with two exceptions:** one failed inactive-user removal and the uncompleted PIM change. The report's limitations and follow-up actions are part of the project outcome and should remain visible in the portfolio.

## Evidence register and verification limitations

The project team was instructed not to upload screenshots, and the team no longer has access to the Christtech tenant. This repository therefore documents outcomes from the final project report and does not claim independent verification through original tenant screenshots or audit logs.

See the [formal evidence register](evidence-register.md) for the documentary basis of each reported result, the corroborating records that would ordinarily be expected, and the current verification status. The [evidence checklist](evidence-checklist.md) records evidence limitations and safeguards. Do not create or backdate screenshots, logs, approvals or timestamps.

