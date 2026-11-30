# Microsoft 365 Governance Audit & Remediation — Portfolio Case Study

**Organisation / case study:** Christtech  
**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Environment:** Live Microsoft 365 tenant  
**Project type:** Microsoft 365 administration, governance review and remediation

## Project overview

This project reviewed Christtech's Microsoft 365 environment to identify governance and security hygiene issues, plan remediation, and carry out selected cleanup activities. The review covered Microsoft Teams, SharePoint Online, Exchange Online and Microsoft Entra ID.

The project followed three stages: discovery, remediation planning and execution. The team documented completed work, incomplete changes, residual risks and recommended follow-up controls.

## Business and technical challenge

The tenant review identified several areas requiring attention:

- Unused or underused Microsoft Teams requiring lifecycle decisions.
- External B2B guest accounts requiring access review.
- Inactive users whose mailboxes and licences needed cleanup.
- Standing Global Administrator assignments requiring privileged-access review.
- Governance improvements recommended for labels, data loss prevention, group lifecycle and access reviews.

## Scope and tools

**Microsoft 365 workloads**
- Microsoft Teams
- SharePoint Online
- Exchange Online
- Microsoft Entra ID

**Administrative tools**
- Microsoft 365 admin center
- Microsoft Teams admin center
- SharePoint admin center
- Exchange admin center
- Microsoft Entra admin center

Microsoft Entra Privileged Identity Management (PIM) was included in the remediation plan, but the planned role-assignment change could not be completed during this project cycle.

## Work performed

### 1. Discovery and assessment

The team reviewed the tenant and reported:

- 12 Microsoft Teams, all with owners.
- 20.25 GB SharePoint storage used at discovery.
- 4 B2B guest accounts.
- 0 custom app registrations.
- 104 mailboxes, including 18 associated with users confirmed inactive.
- 5 standing Global Administrators.
- 239 user accounts before remediation.

### 2. Remediation planning

The team developed a plan to archive or delete unused Teams, remove unnecessary guest access, convert inactive-user mailboxes to shared mailboxes and remove licences, and move standing Global Administrator assignments to PIM-eligible access.

### 3. Execution and validation

Reported results:

| Activity | Result |
|---|---|
| Teams lifecycle cleanup | 4 archived, 5 deleted, 3 retained |
| Guest access cleanup | All 4 identified guest accounts removed |
| Inactive-user cleanup | 17 of 18 completed; 1 remained outstanding |
| Privileged access | PIM migration not completed; all 5 Global Administrators remained standing |

The report estimated licence savings of $119 per month and $1,428 per year, using an assumed licence price of $7 per month. These figures are estimates, not verified billing credits.

## Outcome and business value

The project reduced the number of guest accounts and completed most of the identified inactive-user cleanup. It also reviewed the lifecycle of all 12 Teams and documented a path for improving privileged access and Microsoft 365 governance.

The work produced a structured record of discovery findings, remediation decisions, execution status, limitations and recommendations. It also identified work that must not be represented as complete: one inactive-user cleanup and the planned PIM migration remained outstanding.

## Skills and knowledge demonstrated

This project provided practical exposure to:

- Microsoft 365 tenant discovery and administration.
- Microsoft Teams lifecycle management.
- Microsoft Entra ID guest access review.
- Exchange Online mailbox administration concepts.
- Inactive account and licence cleanup.
- Privileged access management concepts and PIM planning.
- Governance risk assessment and remediation planning.
- Change logging and evidence planning.
- SOC 2 control mapping at an indicative project level.
- Technical documentation using Markdown and GitHub.

## Lessons and outstanding recommendations

The project highlighted the importance of planning privileged-access changes around tenant readiness, validating the business ownership of collaboration resources before deletion, and collecting evidence at the time changes are made.

Recommended follow-up actions include:

1. Resolve the remaining inactive-user/mailbox cleanup.
2. Reassess and complete the PIM migration for the five standing Global Administrators.
3. Confirm deleted Teams and associated SharePoint sites with owners within the reported restoration window.
4. Implement sensitivity labels, Teams DLP, group creation restrictions and group expiration.
5. Establish quarterly guest access reviews.
6. Configure alerts for Global Administrator role assignments.
7. Capture and retain approved audit evidence for future changes.

## Project evidence and supporting documentation

- [Main project repository README](../README.md)
- [Sanitised project report](Christtech-M365-Governance-Report.md)
- [Project dashboard](project-dashboard.md)
- [Execution change log](../phase3-execution/change-log.csv)
- [Evidence collection checklist](../phase3-execution/evidence-checklist.md)
- [Microsoft 365 governance architecture diagram](../diagrams/source/m365-governance-architecture.md)
- [Lessons learned and recommendations](lessons-learned-and-recommendations.md)
- [Indicative SOC 2 control mapping](../phase2-plan/soc2-control-mapping.md)

## How to describe this project in an interview

“I was part of a team that carried out a Microsoft 365 governance audit and remediation project for a live tenant. We reviewed Teams, SharePoint, Exchange Online and Microsoft Entra ID, identified unused collaboration resources, guest accounts, inactive users and standing privileged roles, and planned and executed cleanup activities. We archived four Teams, deleted five, removed four guest accounts and completed 17 of 18 inactive-user cleanup actions. We also identified that the PIM migration could not be completed and documented the remaining risks and recommendations.”

Adapt this statement to accurately reflect your own contribution and be prepared to explain which tasks you personally performed.

## Important limitations and confidentiality

Screenshots were not captured during execution. Any evidence collected afterwards must be labelled retrospective and validated against its source and date. Do not include production tenant identifiers, user names, email addresses, object IDs, credentials, tokens or unredacted administrative exports in a portfolio.

This is a portfolio case study based on the project report. It is not an independent audit opinion, SOC 2 examination report, certification or assurance statement.
