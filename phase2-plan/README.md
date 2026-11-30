# Phase 2 — Remediation Planning

## Purpose

Translate validated discovery findings into a prioritised, measurable remediation roadmap. The plan should reduce risk while preserving business operations, retention obligations and approved access.

## Planning principles

1. Least privilege and separation of duties.
2. Business-owner validation before removing access or resources.
3. Change approval, communication and rollback planning.
4. Data retention and legal-hold checks before mailbox or content actions.
5. Test changes in a controlled scope before broad deployment.
6. Evidence-based closure and post-change validation.

## Remediation workstreams

| Workstream | Recommended action | Priority | Completion evidence |
|---|---|---|---|
| Privileged access | Review Global Administrator assignments; remove unjustified standing access only after approval; use PIM eligible assignments and appropriate activation controls | High | Approved role review, before/after assignment export, activation test |
| Former employee mailboxes | Validate HR status, retention, legal holds, delegates and business owner; apply approved offboarding process | High | Approved leaver record, mailbox configuration and access validation |
| Guest identities | Confirm sponsor, vendor relationship, business need and last sign-in; remove or expire access only after owner approval | High | Owner attestation and guest review outcome |
| App registrations | Establish accountable owners; review API permissions, secrets/certificates and credential expiry | High | Application inventory, owner approval, permission review |
| Teams lifecycle | Validate owners and activity; contact owners; archive or delete only under approved lifecycle policy | Medium | Owner confirmations, lifecycle decision and action log |
| Information protection | Define classification scheme and label design; assess licensing and pilot policies | Medium | Approved classification design, pilot test and policy evidence |
| SharePoint capacity | Review site usage, growth, retention and lifecycle; plan capacity actions | Medium | Capacity report and approved lifecycle actions |

Priorities above are proposed planning priorities. Confirm them against validated findings and business impact.

## Implementation plan format

For each action, record:

- Finding ID and risk rating.
- Proposed change and business justification.
- Responsible owner and approver.
- Dependencies and licensing requirements.
- Scope and affected users/resources.
- User communication and maintenance window.
- Test plan and measurable success criteria.
- Rollback plan.
- Change reference and implementation date.
- Evidence location and reviewer sign-off.

## Suggested delivery sequence

1. Confirm stakeholders, scope and approvals.
2. Validate privileged access and urgent identity risks.
3. Review leaver mailboxes and external guest access.
4. Establish app ownership and permission-review process.
5. Implement collaboration lifecycle governance.
6. Design and pilot information-protection controls.
7. Review SharePoint capacity and lifecycle.
8. Validate controls, capture evidence and report residual risks.

Sequence is indicative; dependencies, legal requirements and operational constraints may change it.

## Documents

- [SOC 2 control mapping](soc2-control-mapping.md)
- [Decision register](decision-register.md)

## Phase exit criteria

- Each finding has a proposed action, owner and priority.
- Approvals and dependencies are identified.
- Success criteria and rollback steps are documented.
- Control mappings are reviewed by an appropriate control owner.
- Remediation status is supported by evidence.

**Status:** Planning framework documented. Attach the approved remediation plan and its PDF/DOCX versions when available.
