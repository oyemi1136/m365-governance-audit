# Christtech Microsoft 365 Governance Audit — Project Dashboard

**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Environment:** Live Microsoft 365 tenant  
**Project status:** Remediation substantially completed; follow-up actions remain.

> This dashboard summarises the figures in the project report. Percentages are calculated from the reported counts and are not independently verified. The project did not capture screenshots during execution.

## At-a-glance metrics

| Metric | Reported figure | Interpretation |
|---|---:|---|
| User accounts before remediation | 239 | Initial tenant account count |
| Teams reviewed | 12 | All 12 had owners |
| Mailboxes reviewed | 104 | 18 associated with users confirmed inactive |
| SharePoint storage at discovery | 20.25 GB | Reported starting point |
| B2B guest accounts identified | 4 | All 4 were removed |
| Custom app registrations | 0 | Found during discovery |
| Standing Global Administrators | 5 | All 5 remained standing after the project |

## Remediation results

| Workstream | Planned / identified | Completed | Remaining / status |
|---|---:|---:|---|
| Teams archive | 4 | 4 | Complete |
| Teams deletion | 5 | 5 | Complete |
| Teams retained | 3 | 3 | Retained as planned |
| Guest account removal | 4 | 4 | Complete |
| Inactive-user mailbox/licence cleanup | 18 | 17 | 1 outstanding |
| Global Administrator PIM migration | 5 | 0 | Not completed; all 5 remain standing |

### Completion indicators

- **Guest account removal:** 4 of 4 (100%) reported complete.
- **Inactive-user cleanup:** 17 of 18 (approximately 94.4%) reported complete.
- **Teams disposition:** 12 of 12 reviewed and assigned an outcome: 4 archived, 5 deleted and 3 retained.
- **PIM migration:** 0 of 5 completed in this project cycle.

## Reported licence-cost estimate

| Item | Estimate |
|---|---:|
| Licences removed | 17 |
| Assumed cost per licence / month | $7 |
| Estimated monthly saving | $119 |
| Estimated annual saving | $1,428 |

These are estimates based on the unit price stated in the report. They are not confirmed billing credits or invoice savings.

## Technology and administrative tools

- Microsoft 365 admin center
- Microsoft Teams admin center
- SharePoint admin center
- Exchange admin center
- Microsoft Entra admin center
- Microsoft Entra Privileged Identity Management (PIM) — planned, but the change could not be completed

## Skills demonstrated

The project work and documentation demonstrate experience with:

1. Microsoft 365 tenant discovery and administrative review.
2. Microsoft Teams lifecycle assessment and cleanup.
3. Microsoft Entra B2B guest account review and removal.
4. Exchange Online mailbox review and inactive-user cleanup.
5. Licence optimisation and cost estimation.
6. Privileged access review and PIM remediation planning.
7. Risk identification, remediation planning and change documentation.
8. SOC 2 control mapping at an indicative project level.
9. Evidence planning, reporting and communicating residual risk.

## Outstanding risks and next actions

| Priority | Follow-up action | Current status |
|---|---|---|
| High | Resolve the one remaining inactive-user/mailbox cleanup | Outstanding |
| High | Reassess and complete PIM migration for five Global Administrators | Not completed |
| High | Confirm deleted Teams and associated SharePoint sites with owners within the reported restoration window | Follow-up required |
| Medium | Implement sensitivity labels and Teams DLP | Recommended; not implemented |
| Medium | Restrict group creation and configure 365-day group expiration | Recommended; not implemented |
| Medium | Establish quarterly guest access reviews | Recommended; not implemented |
| Medium | Configure Global Administrator assignment alerts | Recommended; not implemented |
| Medium | Collect retrospective audit evidence where available and capture evidence during future changes | Evidence not captured during execution |

## Evidence status

Screenshots were not captured during the execution period. The report identifies administrative audit logs and current resource lists as possible verification sources. Evidence collected after the work must be labelled **retrospective** and should be checked against its source and date.

See the [formal evidence register](../phase3-execution/evidence-register.md), [evidence collection checklist](../phase3-execution/evidence-checklist.md) and [execution change log](../phase3-execution/change-log.csv).

## Project deliverables

- [Main project README](../README.md)
- [Full sanitised project report](Christtech-M365-Governance-Report.md)
- [Lessons learned and recommendations](lessons-learned-and-recommendations.md)
- [Microsoft 365 governance architecture diagram](../diagrams/source/m365-governance-architecture.md)
- [SOC 2 control mapping](../phase2-plan/soc2-control-mapping.md)

## Portfolio and confidentiality note

This dashboard intentionally excludes tenant IDs, account names, email addresses, object IDs and other production identifiers. Do not publish unredacted tenant exports, screenshots, credentials or access tokens. A private GitHub repository is not a replacement for approved organisational evidence storage.

## Disclaimer

This is a portfolio summary of reported project work, not an independent audit opinion, SOC 2 examination report, certification or assurance statement. Outcomes and estimates should be corroborated using authorised organisational records.
