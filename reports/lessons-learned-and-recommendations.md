# Christtech Microsoft 365 Governance Audit — Lessons Learned and Recommendations

**Project:** Christtech Microsoft 365 Governance Audit  
**Reporting date:** 30 November 2026  
**Project phases:** Discovery, planning, and execution

## 1. Project conclusion

Group 3 reviewed Christtech's live Microsoft 365 environment across Microsoft Teams, SharePoint, Exchange Online, and Microsoft Entra ID. The work identified unused Teams, inactive licensed users, guest accounts, and standing Global Administrator assignments.

The team completed the planned Teams cleanup and guest-account removal. It also completed 17 of the 18 inactive-user mailbox and licence cleanups. The planned Privileged Identity Management (PIM) change could not be completed because the tenant's state and usage did not allow the PIM tasks to run.

The project therefore delivered useful improvements to resource management and access hygiene, but it did not close every identified governance gap. In particular, all five Global Administrators remained on standing assignments, one inactive-user cleanup remained outstanding, and several preventive and monitoring controls were not implemented during this cycle.

## 2. Key outcomes

| Area | Outcome | Status |
|---|---|---|
| Microsoft Teams | 12 reviewed: 4 archived, 5 deleted, 3 retained | Completed |
| Guest access | All 4 identified guest accounts removed | Completed |
| Inactive users and licences | 17 of 18 inactive-user cleanups completed | Partially completed |
| Privileged access | 5 Global Administrators identified; PIM eligibility not applied | Outstanding |
| SharePoint storage | 20.25 GB before; 21.26 GB after, while tenant activity continued | Observed measurement |
| Licence cost | Estimated saving of $119 monthly / $1,428 annually, based on $7 per licence per month | Estimate |

The report states that 239 user accounts existed before remediation and 218 remained after the removal of four guests and 17 inactive users. It also notes that the storage measurement increased during the period because activity was still running on the tenant.

## 3. Lessons learned

### 3.1 Discovery should cover both resources and access

Reviewing Teams, guest accounts, mailboxes, and privileged roles helped identify different types of governance issues in one audit. The discovery phase also found that all 12 Teams had owners and that there were no custom app registrations, so unnecessary ownership or application cleanup was not required.

### 3.2 Remediation depends on tenant readiness

The PIM work could not be completed because of the tenant's state and usage. This demonstrates the importance of checking licensing, configuration, prerequisites, and operational constraints before scheduling privileged-access changes.

### 3.3 Changes need a clear validation and evidence plan

Screenshots were not captured during execution. The report indicates that available admin-centre audit logs and current resource lists may still help verify the actions. Future projects should plan evidence collection before making changes and record validation results immediately afterwards.

### 3.4 Remediation should track exceptions to closure

Seventeen inactive-user cleanups were successful, while one remained outstanding. Recording the exception separately makes it clear that the task is partially complete and needs follow-up rather than being reported as fully resolved.

### 3.5 Governance requires ongoing controls

Removing existing guest accounts and unused Teams improves the current state, but recurring reviews, expiration policies, sensitivity labels, DLP, and alerting are needed to help prevent similar issues from building up again.

## 4. Recommendations and priority

| Priority | Recommendation | Reason / intended outcome |
|---|---|---|
| Critical | Resolve the PIM limitation and move Global Administrators to eligible-only assignments, retaining two emergency break-glass accounts as permanent assignments as proposed in the report | Reduce standing privileged access and support least privilege |
| High | Investigate and complete the one outstanding inactive-user mailbox and licence cleanup, following the organisation's approval and retention requirements | Close the remaining inactive-account exception |
| High | Confirm with relevant Team owners whether any deleted Teams or associated SharePoint sites need restoration before the 30-day restoration window closes | Avoid unintended loss of required collaboration data |
| High | Introduce quarterly guest access reviews | Ensure external access remains authorised |
| Medium | Create sensitivity labels and a Teams DLP policy for payment-card numbers and personal data | Improve identification and protection of sensitive information |
| Medium | Restrict Microsoft 365 group creation to an approved Team-Creators group and configure a 365-day group expiration policy | Improve lifecycle and sprawl management |
| Medium | Configure an alert when a Global Administrator role is assigned | Improve monitoring of privileged-role changes |
| High | Capture screenshots and export relevant audit logs for future changes | Make remediation traceable and easier to validate |

Priorities are proposed project follow-up priorities, not a formal risk rating from an external auditor.

## 5. Evidence and reporting limitations

- Screenshots were not captured during this execution cycle.
- The report identifies one inactive-user cleanup as outstanding.
- PIM was not implemented; all five Global Administrators remained on standing assignments.
- Sensitivity labels, group creation restrictions, 365-day group expiration, quarterly guest access reviews, Teams DLP, and Global Administrator assignment alerts were not implemented during this cycle.
- The licence saving is an estimate based on the $7 monthly basic-licence price used in the report. It should be checked against actual licence billing before being treated as a confirmed financial saving.
- The SOC 2 control mapping in the report is indicative and should be confirmed with an appropriately qualified auditor. The project does not claim that Christtech achieved SOC 2 compliance or certification.

## 6. Suggested follow-up sequence

1. Confirm the status and recovery requirements for the five deleted Teams and their associated SharePoint sites.
2. Investigate the remaining inactive-user cleanup and document its resolution or reason for continued exception.
3. Assess the tenant prerequisites and resolve the blocker preventing PIM implementation.
4. Implement and test the proposed sensitivity, DLP, group lifecycle, guest review, and privileged-role alert controls.
5. Capture and securely store authorised evidence for each future change, with sensitive information redacted before adding any portfolio artefacts.
6. Update the change log, evidence checklist, and project status when each follow-up item is actually completed.

## 7. Final statement

The Christtech audit completed important cleanup activities across Teams, guest access, and inactive-user licensing. It also identified privileged-access and governance controls that require further work. The most important next steps are to resolve the PIM limitation, close the remaining inactive-user exception, and introduce recurring access reviews, information-protection controls, and monitoring. These actions will help strengthen the tenant's ongoing Microsoft 365 governance.
