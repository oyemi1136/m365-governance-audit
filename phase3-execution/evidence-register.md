# Christtech Microsoft 365 Governance Audit — Evidence Register

**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Evidence approach:** Report-based documentation; no screenshots are included.

## 1. Purpose

This register identifies the documentary basis for the results recorded in the project portfolio, the evidence that would ordinarily support each result, and the verification limitations. It is designed to preserve traceability without uploading screenshots or confidential production-tenant records.

## 2. Evidence handling statement

The project team was instructed not to upload screenshots. No screenshots are included in this repository. The project report is therefore the primary source for the reported discovery figures, remediation activities and outcomes documented here.

The project team no longer has access to the Christtech Microsoft 365 tenant. As a result, current-state checks and retrospective retrieval of tenant audit logs cannot be performed by the team at this time. This register does not claim that the actions have been independently verified using original tenant logs.

This limitation is disclosed rather than addressed by creating, reconstructing or backdating evidence. No user-level exports, personal identifiers, tenant identifiers, credentials or access tokens should be added to this portfolio.

## 3. Evidence register

| ID | Workstream / reported result | Primary documentary source | Additional evidence that would ordinarily corroborate the result | Current evidence status |
|---|---|---|---|---|
| ER-01 | 12 Teams reviewed; 4 archived, 5 deleted and 3 retained | Final Christtech project report | Teams inventory, relevant Microsoft 365 audit events and approved change records | Report-documented; tenant verification unavailable |
| ER-02 | 4 B2B guest accounts removed; reported remaining count: 0 | Final Christtech project report | Entra guest-user inventory and available directory audit events | Report-documented; tenant verification unavailable |
| ER-03 | 17 of 18 inactive-user mailbox/licence cleanup actions completed; 1 outstanding | Final Christtech project report | Sanitised mailbox status, licence assignment records and relevant audit events | Report-documented; 1 action explicitly outstanding |
| ER-04 | 5 Global Administrators remained standing; PIM migration not completed | Final Christtech project report | Entra role assignment view and PIM configuration/status | Report-documented; change not completed |
| ER-05 | SharePoint storage: 20.25 GB at discovery and 21.26 GB after the activity | Final Christtech project report | SharePoint storage usage report with collection dates | Report-documented; values may change over time |
| ER-06 | User account count: 239 before and 218 after reported removals | Final Christtech project report | Sanitised aggregate account counts from authorised directory reports | Report-documented; no user-level export retained here |
| ER-07 | Estimated licence saving: $119 monthly / $1,428 annually | Calculation based on 17 licences and the $7 monthly unit price stated in the report | Approved licence price and billing records | Estimate only; not verified invoice savings |

## 4. Evidence classification

For clarity, this repository distinguishes the following:

- **Report-documented:** A result or activity is stated in the final project report. This establishes what the project report records; it is not the same as independent verification.
- **Independently verified:** Supported by an authoritative source record that has been reviewed and retained with appropriate authorisation. No such tenant audit-log or screenshot evidence is included in this repository.
- **Outstanding / not completed:** The report explicitly records that the action was not completed or that an exception remained.
- **Not available:** The team cannot currently retrieve the relevant tenant record because it no longer has access.

## 5. Evidence limitations and integrity

1. Screenshots were not uploaded in accordance with the project instruction.
2. The team no longer has access to the tenant, so it cannot retrieve current configuration views or historical audit logs.
3. Some current-state records, even if later obtained by an authorised tenant administrator, may corroborate the present configuration but may not prove who performed a historical action or exactly when it occurred.
4. The results in this portfolio must be described as reported project outcomes, not independently audited or independently verified results.
5. The PIM migration remains incomplete, and one inactive-user cleanup action remains outstanding according to the report.
6. SOC 2 references in the project documentation are indicative control mappings only; they do not establish SOC 2 compliance or certification.

## 6. Recommended organisational evidence retention for future projects

For future authorised administrative work, the organisation should retain evidence in its approved internal repository, not necessarily in a public portfolio. A suitable evidence pack may include:

- Approved change request or work item reference.
- Date, time and administrator role responsible for the change.
- Relevant audit-log event or export.
- Sanitised before-and-after configuration or inventory record.
- Validation result and exception details.
- Reviewer or approver sign-off, where required by the organisation.

The evidence pack should follow the organisation's access-control, privacy, retention and information-classification requirements.

## 7. Related project records

- [Final sanitised project report](../reports/Christtech-M365-Governance-Report.md)
- [Execution summary and results](README.md)
- [Evidence collection checklist](evidence-checklist.md)
- [Execution change log](change-log.csv)
- [Project dashboard](../reports/project-dashboard.md)
- [SOC 2 control mapping](../phase2-plan/soc2-control-mapping.md)
