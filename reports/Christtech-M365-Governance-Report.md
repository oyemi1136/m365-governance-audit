# Christtech Microsoft 365 Governance Audit & Remediation Report

**Project:** Christtech — Phases 1 to 3 (Discovery, Plan, Execution)  
**Prepared for:** Christtech Admin  
**Reporting date:** 30 November 2026  
**Tenant:** Live Microsoft 365 tenant  
**Portfolio copy:** Sanitised transcription of the submitted report

> This Markdown version is provided for portfolio documentation. The submitted Word report contains identifiable names and live-tenant context. This transcription omits the named individual associated with the outstanding account-removal issue. Do not publish raw tenant exports or identifying screenshots.

## 1. Executive summary

Group 3 audited Christtech's live Microsoft 365 tenant and carried out cleanup activities involving Teams, guest accounts and inactive mailboxes. The Global Administrator remediation using PIM could not be completed because of the tenant's state and usage.

- **Teams:** 12 reviewed; 4 archived, 5 deleted and 3 retained.
- **Mailboxes:** 17 of 18 inactive-user removals completed, out of 104 mailboxes; one account remains outstanding.
- **Guests:** all 4 guest accounts removed.
- **Global Administrators:** 5 found and planned for PIM-eligible assignments; change not applied.
- **Cost:** 17 licences freed, estimated saving of $1,428 per year at $7 per licence per month.

No sensitivity labels, expiration policy, access reviews or DLP were configured in this cycle; these are listed as next steps.

## 2. Scope and method

The work was performed on Christtech's live Microsoft 365 tenant between early November and 30 November 2026.

| Item | Detail |
|---|---|
| Team | Group 3 |
| Client | Christtech |
| Tenant | Live production tenant; 239 user accounts before the work |
| Workloads | Teams, SharePoint, Exchange Online, Entra ID |
| Tools | Teams admin center, SharePoint admin center, Exchange admin center, Microsoft 365 admin center, Entra admin center |

The project followed three phases: discover what exists, plan what to change, then carry out approved changes through the admin centers.

## 3. Phase 1 — Discovery

The main findings were unused Teams, inactive licensed users, guest accounts and standing administrator access.

| Area | Finding | Note |
|---|---:|---|
| Teams | 12 | All had owners; none ownerless |
| SharePoint storage | 20.25 GB | Total used across sites |
| Guest users | 4 | B2B guests in Entra ID |
| App registrations | 0 | No custom apps in the tenant |
| Mailboxes | 104 | 18 belonged to users confirmed inactive |
| Global Administrators | 5 | Standing/permanent assignments |
| User accounts | 239 | Total before remediation |

Orphaned-Team detection found no Teams without an owner, so ownership cleanup was not needed.

## 4. Phase 2 — Remediation plan

| Area | Planned action | Quantity |
|---|---|---:|
| Teams | Archive | 4 |
| Teams | Delete | 5 |
| Teams | Keep | 3 |
| Guests | Remove | All 4 |
| Mailboxes | Convert to shared and remove licence | 18 |
| Global Administrators | Move to PIM-eligible | All 5 |

Archived Teams become read-only, with files remaining available. The report states that deleted Teams and their SharePoint sites can be restored for 30 days. Owner confirmation was needed before guest removal.

Sensitivity labels, group creation policy, 365-day expiration, access reviews and DLP were not part of the plan for this cycle.

## 5. Phase 3 — Execution

| Action | Where | Status |
|---|---|---|
| Archive 4 Teams | Teams admin center | Done |
| Delete 5 Teams and associated SharePoint sites | Teams admin center | Done |
| Remove 18 inactive users/accounts and licences | Exchange and Microsoft 365 admin centers | 17 done, 1 failed |
| Remove guest users | Entra admin center | Done |
| Move 5 Global Administrators to PIM-eligible | Entra admin center (PIM) | Not completed |

**PIM:** The tenant's current state and usage did not allow the PIM tasks to run. The 5 Global Administrators therefore remain as they were.

**Mailbox removal:** 17 of 18 removals completed. One account kept failing and remains outstanding.

**Evidence:** Screenshots were not taken during execution. The actions can still be verified from admin center audit logs and current Teams, guest and mailbox lists.

Not carried out: sensitivity labels, group creation policy, expiration policy, quarterly guest access review, Teams DLP and the Global Admin alert flow.

## 6. Results — Before and after

| Measure | Before | After |
|---|---:|---:|
| Active Teams | 12 | 3 (plus 4 archived, read-only) |
| Guest accounts | 4 | 0 |
| Licensed inactive users | 18 | 1 outstanding |
| Inactive users removed | 0 | 17 |
| Standing Global Administrators | 5 | 5 (PIM not applied) |
| SharePoint storage used | 20.25 GB | 21.26 GB |

The report notes that the 239 user accounts before the work included the 4 guests. It records 218 remaining after the 4 guests and 17 inactive users were removed. Storage rose to 21.26 GB because activity was still running on the tenant.

### Cost impact

Annual licence saving = 17 licences × $7 per licence per month × 12 months = **$1,428 per year** (approximately $119 per month).

The calculation uses the $7 basic licence price stated in the report.

## 7. Risks, limitations and recommendations

The biggest open risk is that all 5 Global Administrators still hold standing access.

1. **Finish PIM.** Once the tenant allows it, move the Global Administrators to eligible-only assignments and keep two emergency (break-glass) accounts as the only permanent assignments, subject to validation of the emergency-access design.
2. **Keep deleted Teams recoverable.** Deleted Teams and their sites can be restored for 30 days; confirm owners are happy before that window closes.
3. **Add missing controls.** Create sensitivity labels, restrict group creation to a Team-Creators group, set a 365-day group expiration and run quarterly guest access reviews.
4. **Turn on DLP and alerts.** Add a Teams DLP policy for card numbers and personal data, and an alert when a Global Administrator role is assigned.
5. **Capture evidence.** Take screenshots and save audit-log exports for each future change so findings can be reproduced.

Limitations: no screenshots from this cycle; one user removal remains outstanding; the cost figure uses the $7 basic licence price.

## 8. SOC 2 control mapping

| Action | SOC 2 criterion | Status |
|---|---|---|
| Remove inactive users and their licences | CC6.2: remove access when no longer authorised | 17 of 18 done |
| Remove guest accounts | CC6.2 and CC6.3: only authorised external access | Done |
| Archive and delete unused Teams | CC6.1 and C1.2: protect and dispose of information | Done |
| Global Administrators to PIM-eligible | CC6.3: least privilege | Not completed |
| Quarterly guest access review | CC6.2 and CC6.3: periodic access review | Not done |
| Sensitivity labels and DLP | C1.1: identify and protect confidential information | Not done |
| Alert on new Global Administrator | CC7.2: monitor for anomalies | Not done |

This mapping is indicative and should be confirmed with an auditor. It does not establish SOC 2 compliance or certification.
