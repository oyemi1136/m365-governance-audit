# SOC 2 Trust Services Criteria — Control Mapping

## Purpose and important limitation

This document provides an indicative mapping between the Microsoft 365 governance workstreams and relevant SOC 2 Trust Services Criteria (TSC). It is a planning aid, not an official audit opinion, a guarantee of compliance or a substitute for the current AICPA criteria and advice from the organisation's auditor.

The organisation must confirm the applicable criteria, system boundaries, control wording, period and evidence expectations with its SOC 2 practitioner.

## Indicative mapping

| Governance area | Relevant TSC area(s) | Example control objective | Example evidence |
|---|---|---|---|
| Privileged access / PIM | CC6 — Logical and Physical Access Controls | Restrict privileged access to authorised personnel and appropriate time periods | Approved access reviews, role assignments, PIM settings, activation logs |
| Guest lifecycle | CC6 — Logical and Physical Access Controls | Authorise, review and remove external access based on business need | Guest inventory, sponsor attestations, access review records, removal logs |
| Employee offboarding / mailboxes | CC6; CC7 where monitoring is relevant | Revoke or adjust access promptly when employment or engagement ends | HR-triggered tickets, disablement records, mailbox access and retention approvals |
| Application registrations | CC6; CC7 | Assign accountable owners and review application permissions and credentials | App inventory, owner attestations, permission reviews, credential rotation records |
| Teams lifecycle | CC6; CC7 | Govern access to collaboration workspaces and detect inappropriate or stale access | Team ownership records, lifecycle policy, access reviews, archival logs |
| Sensitivity labels / information protection | CC6; C1 — Confidentiality (when applicable) | Classify and protect information according to sensitivity and commitments | Approved classification standard, label configuration, pilot results, user guidance |
| SharePoint sharing and capacity | CC6; C1 (when applicable); A1 if availability commitments apply | Govern information access and support service availability commitments | Sharing settings, site reviews, capacity reports, alerts and response records |
| Change management | CC8 — Change Management | Authorise, test, approve and document system changes | Change tickets, approvals, test results, deployment logs, rollback records |
| Security monitoring and response | CC7 — System Operations | Detect, assess and respond to security events | Alert configuration, incident records, monitoring reviews and response evidence |

## Mapping notes

- CC6, CC7 and CC8 are Common Criteria groupings; confirm the precise criterion and control language in the applicable current framework.
- C1 is relevant where confidentiality commitments and the selected examination scope require it.
- A1 is relevant where availability commitments and the selected examination scope require it.
- A mapping indicates a relationship, not that a control is designed effectively or operating effectively.
- Evidence should demonstrate both control design and operation over the examination period, as applicable.

## Evidence register template

| Evidence ID | Control / objective | Evidence description | Period covered | Owner | Location | Reviewer | Status |
|---|---|---|---|---|---|---|---|
| SOC2-E001 | Privileged access | Approved privileged role review | Pending | Security lead | Pending | Pending | Not collected |
| SOC2-E002 | Guest access | Guest sponsor review and disposition | Pending | Identity lead | Pending | Pending | Not collected |
| SOC2-E003 | Change management | Approved change and test record | Pending | Change owner | Pending | Pending | Not collected |

## Review and approval

Record the reviewer, review date, applicable framework version, scope, exceptions and approval decision before treating this mapping as final.
