# Microsoft 365 Governance Audit & Remediation — Christtech

**Project:** Christtech Microsoft 365 Governance Audit & Remediation  
**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Environment:** Live Microsoft 365 tenant  
**Project phases:** Discovery, remediation planning and execution

## Executive summary

Group 3 reviewed Christtech's Microsoft 365 environment and carried out cleanup activities across Microsoft Teams, Entra ID guest accounts, and inactive-user mailboxes/licences. The planned privileged-access change using Privileged Identity Management (PIM) could not be completed during this project cycle.

### Reported outcomes

| Workstream | Before / planned | Reported outcome |
|---|---:|---|
| Teams | 12 reviewed | 4 archived, 5 deleted, 3 retained |
| Guest accounts | 4 | All 4 removed |
| Inactive-user mailboxes/licences | 18 identified | 17 completed; 1 remains outstanding |
| Standing Global Administrators | 5 | PIM change not applied; all 5 remain standing |
| Licence cost | 17 licences removed | Estimated $119 monthly / $1,428 annually |

The licence estimate uses the report's stated assumption of $7 per licence per month. SharePoint storage was reported as 20.25 GB before and 21.26 GB after the work; the report notes that tenant activity was still running.

## Project context and scope

The work was performed on Christtech's live Microsoft 365 tenant between early November and 30 November 2026. The tenant had 239 user accounts before the work. The workloads covered were Microsoft Teams, SharePoint, Exchange Online and Microsoft Entra ID.

Administrative portals used:
- Teams admin center
- SharePoint admin center
- Exchange admin center
- Microsoft 365 admin center
- Microsoft Entra admin center

## Project objectives

1. Discover and document the current Microsoft 365 environment.
2. Identify unused Teams, guest accounts, inactive licensed users and standing privileged access.
3. Plan safe and approved remediation actions.
4. Execute approved cleanup actions through the relevant admin centers.
5. Record incomplete work, limitations, residual risks and recommended next steps.

## Project documentation

Use the links below to explore the project by phase and deliverable.

### Phase 1 — Discovery
The discovery identified 12 Teams, 20.25 GB SharePoint storage used, 4 B2B guest accounts, 0 custom app registrations, 104 mailboxes (including 18 belonging to users confirmed inactive), 5 standing Global Administrators and 239 user accounts before remediation. All 12 Teams had owners; no ownerless Teams were found.

- [Phase 1 discovery overview](phase1-discovery/README.md)
- [Discovery exports — documentation and handling notes](phase1-discovery/exports/README.md)
- [Discovery dashboard — documentation](phase1-discovery/dashboard/README.md)
- [Discovery summary — reported baseline metrics](phase1-discovery/dashboard/discovery-summary.md)

### Phase 2 — Remediation planning
The plan covered archiving 4 Teams, deleting 5 Teams, retaining 3 Teams, removing all 4 guests, converting 18 inactive-user mailboxes to shared and removing licences, and moving all 5 Global Administrators to PIM-eligible assignments.

- [Phase 2 remediation plan](phase2-plan/README.md)
- [Decision register](phase2-plan/decision-register.md)
- [SOC 2 control mapping](phase2-plan/soc2-control-mapping.md)

### Phase 3 — Execution
Four Teams were archived, five deleted and three retained. All four guest accounts were removed. Seventeen of 18 inactive-user cleanups were completed. The PIM change was not completed.

- [Phase 3 execution overview](phase3-execution/README.md)
- [Execution change log](phase3-execution/change-log.csv)
- [Evidence collection checklist](phase3-execution/evidence-checklist.md)
- [Screenshot evidence guidance](phase3-execution/screenshots/README.md)

### Reports and project conclusions

- [Project dashboard — metrics, outcomes and skills](reports/project-dashboard.md)
- [Portfolio case study — interview-ready project summary](reports/portfolio-case-study.md)
- [Full project report — sanitised Markdown version](reports/Christtech-M365-Governance-Report.md)
- [Lessons learned and recommendations](reports/lessons-learned-and-recommendations.md)

### Supporting materials

- [Diagram source documentation](diagrams/source/README.md)
- [Microsoft 365 governance architecture diagram](diagrams/source/m365-governance-architecture.md)
- [Diagram exports documentation](diagrams/exports/README.md)
- [Announcement template](templates/1-announcement.md)
- [Team owner confirmation template](templates/2-team-owner-confirmation.md)
- [Guest confirmation template](templates/3-guest-confirmation.md)
- [Logic App documentation placeholder](phase3-execution/logic-app/README.md)

## Results and limitations

- Active Teams: 12 before; 3 active after, plus 4 archived read-only Teams.
- Guests: 4 before; 0 after.
- Inactive licensed users: 18 before; 1 outstanding after.
- Standing Global Administrators: 5 before and 5 after; PIM not applied.
- SharePoint storage: 20.25 GB before; 21.26 GB after.
- Screenshots were not captured during execution. The report identifies admin center audit logs and current Teams, guest and mailbox lists as potential verification sources.

The original report identifies one failed inactive-user removal by name. This portfolio copy deliberately omits that individual's name. Keep user-level identifiers out of portfolio materials.

## Outstanding actions

1. Resolve the remaining inactive-user/mailbox removal through the approved process.
2. Complete PIM privileged-access remediation when the tenant permits it; review the proposed emergency-access arrangement before changing permanent assignments.
3. Confirm deleted Teams and associated SharePoint sites with owners before the reported 30-day restoration window expires.
4. Implement and validate sensitivity labels, group creation restrictions, 365-day group expiration and quarterly guest access reviews.
5. Configure the proposed Teams DLP policy and Global Administrator assignment alert.
6. Collect retrospective evidence where available and capture screenshots and audit-log exports for future changes. Clearly label evidence collected after implementation as retrospective.

## SOC 2 mapping

The report provides an indicative mapping to CC6.1, CC6.2, CC6.3, C1.2, C1.1 and CC7.2. This mapping is not an audit opinion or proof of SOC 2 compliance. See the [SOC 2 control mapping](phase2-plan/soc2-control-mapping.md).

## Evidence and confidentiality

This project involved a live production tenant. Do not publish raw tenant exports, personal data, account names, email addresses, tenant IDs, screenshots with identifiable details, access tokens or credentials. The repository is currently private, but private repositories are not a substitute for approved evidence storage. Upload only sanitised evidence that the organisation authorises for portfolio use.

## Author and contributors

Prepared by Group 3 as identified in the project report. GitHub portfolio maintained by [@oyemi1136](https://github.com/oyemi1136).

## Disclaimer

This is a project report and indicative control mapping. It is not an independent SOC 2 examination report, certification, or assurance opinion. Results and figures above are reported project outcomes and should be supported by the organisation's audit logs and administrative records.
