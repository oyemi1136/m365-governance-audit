# Microsoft 365 Governance Audit & Remediation — Christtech

**Project:** Christtech Microsoft 365 Governance Audit & Remediation  
**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Environment:** Live Microsoft 365 tenant  
**Project phases:** Discovery, remediation planning and execution

## Executive summary

Group 3 reviewed Christtech's Microsoft 365 environment and carried out approved cleanup activities across Microsoft Teams, Entra ID guest accounts and inactive-user mailboxes/licences. The planned privileged-access change using Privileged Identity Management (PIM) could not be completed during this project cycle.

### Reported outcomes

| Workstream | Before / planned | Reported outcome |
|---|---:|---|
| Teams | 12 reviewed | 4 archived, 5 deleted, 3 retained |
| Guest accounts | 4 | All 4 removed |
| Inactive-user mailboxes/licences | 18 identified | 17 completed; 1 remains outstanding |
| Standing Global Administrators | 5 | PIM change planned but not applied; all 5 remain standing |
| Licence cost | 17 licences removed | Estimated $119 monthly / $1,428 annually |

The licence estimate uses the report's stated assumption of $7 per licence per month. SharePoint storage was reported as 20.25 GB before and 21.26 GB after the work; the report notes that tenant activity was still running.

## Project context and scope

The work was performed on Christtech's live Microsoft 365 tenant between early November and 30 November 2026. The tenant had 239 user accounts before the work. The workloads covered were Microsoft Teams, SharePoint, Exchange Online and Microsoft Entra ID.

Administrative portals used, as listed in the report:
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

## Phases

### Phase 1 — Discovery
The discovery identified 12 Teams, 20.25 GB SharePoint storage used, 4 B2B guest accounts, 0 custom app registrations, 104 mailboxes (including 18 belonging to users confirmed inactive), 5 standing Global Administrators and 239 user accounts before remediation. All 12 Teams had owners; no ownerless Teams were found. See [Phase 1 documentation](phase1-discovery/README.md).

### Phase 2 — Remediation planning
The plan covered archiving 4 Teams, deleting 5 Teams, retaining 3 Teams, removing all 4 guests, converting 18 inactive-user mailboxes to shared and removing licences, and moving all 5 Global Administrators to PIM-eligible assignments. See [Phase 2 documentation](phase2-plan/README.md).

### Phase 3 — Execution
Three of the four planned action groups were completed or substantially completed. The PIM change was not completed. Of the 18 inactive-user removals, 17 succeeded and one failed. See [Phase 3 documentation](phase3-execution/README.md).

## Results and limitations

- Active Teams: 12 before; 3 active after, plus 4 archived read-only Teams.
- Guests: 4 before; 0 after.
- Inactive licensed users: 18 before; 1 outstanding after.
- Standing Global Administrators: 5 before and 5 after; PIM not applied.
- SharePoint storage: 20.25 GB before; 21.26 GB after.
- Screenshots were not captured during execution. The report identifies admin center audit logs and current Teams, guest and mailbox lists as verification sources.

The original report identifies one failed inactive-user removal by name. This portfolio README deliberately omits that individual's name; keep all user-level identifiers out of public portfolio materials.

## Outstanding actions

1. Resolve the remaining inactive-user/mailbox removal through the approved process.
2. Complete PIM privileged-access remediation when the tenant permits it; review the proposed emergency-access arrangement before changing permanent assignments.
3. Confirm deleted Teams and associated SharePoint sites with owners before the reported 30-day restoration window expires.
4. Implement and validate sensitivity labels, group creation restrictions, 365-day group expiration and quarterly guest access reviews.
5. Configure the proposed Teams DLP policy and Global Administrator assignment alert.
6. Capture and retain screenshots and audit-log exports for future changes.

## SOC 2 mapping

The report provides an indicative mapping to CC6.1, CC6.2, CC6.3, C1.2, C1.1 and CC7.2. The mapping is not an audit opinion or proof of SOC 2 compliance. See [SOC 2 control mapping](phase2-plan/soc2-control-mapping.md).

## Repository structure

```text
m365-governance-audit/
├── README.md
├── reports/
│   └── Christtech-M365-Governance-Report.md
├── phase1-discovery/
├── phase2-plan/
├── phase3-execution/
├── diagrams/
└── templates/
```

## Evidence and confidentiality

This project involved a live production tenant. Do not publish raw tenant exports, personal data, account names, email addresses, tenant IDs, screenshots with identifiable details, access tokens or credentials. The repository is currently private, but private repositories are not a substitute for approved evidence storage. Upload only sanitised evidence that the organisation authorises for portfolio use.

## Author and contributors

Prepared by Group 3 as identified in the project report. GitHub portfolio maintained by [@oyemi1136](https://github.com/oyemi1136).

## Disclaimer

This is a project report and indicative control mapping. It is not an independent SOC 2 examination report, certification, or assurance opinion. All results and figures above are reported project outcomes and should be supported by the organisation's audit logs and administrative records.
