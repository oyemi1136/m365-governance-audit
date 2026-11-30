# Microsoft 365 Governance Audit and Remediation

**Case study:** Mercer Logistics Technologies (fictional organisation)  
**Project type:** Microsoft 365 security, governance and compliance audit  
**Status:** Assessment and documentation project  
**Repository visibility:** Private

## Executive overview

This project documents a governance and security audit of a fictional 220-person SaaS company, Mercer Logistics Technologies. The organisation grew from approximately 30 to 220 employees over four years and had accumulated identity, collaboration, application and information-governance risks.

The engagement is structured around discovery, remediation planning and execution/evidence. Its goal is to establish a clearer, more defensible Microsoft 365 governance baseline and support preparation for a SOC 2 assessment. A project or control mapping is not, by itself, proof of SOC 2 compliance or certification.

## Business context and initial risk indicators

The scenario supplied for this case study included:

| Area | Initial observation | Governance concern |
|---|---:|---|
| Microsoft Teams | 340 teams with no known activity | Unowned or stale collaboration spaces |
| External identities | 180 B2B guest accounts; about half associated with former vendors | Excessive or outdated external access |
| App registrations | 450 registrations without owner tracking | Unmanaged application identities and permissions |
| Exchange Online | 60 former-employee mailboxes still active/licensed | Inappropriate access, retention and licensing exposure |
| Privileged access | 15 standing Global Administrators | Excessive persistent privilege |
| Information protection | No sensitivity labels or expiration policy | Weak information classification and lifecycle governance |
| SharePoint Online | Shared storage quota at 68% | Capacity planning and information lifecycle concern |

These figures are scenario inputs, not live tenant measurements. Replace or supplement them with appropriately anonymised discovery exports where available.

## Objectives

1. Inventory key Microsoft 365 resources and governance settings.
2. Identify identity, privileged-access, collaboration, application and information-protection risks.
3. Classify findings by severity and business impact.
4. Define prioritised, owner-assigned remediation actions.
5. Map relevant activities to applicable SOC 2 Trust Services Criteria (TSC).
6. Maintain an auditable record of decisions, changes, approvals and validation evidence.

## Scope

- Microsoft Entra ID: users, guests, app registrations and identity governance.
- Privileged Identity Management (PIM): privileged role assignments and just-in-time access.
- Exchange Online: former employee mailboxes, access, retention and licensing considerations.
- Microsoft Teams: ownership, activity and lifecycle.
- SharePoint Online: storage, sharing, information protection and lifecycle.
- Microsoft Purview capabilities: sensitivity labels and related information-protection controls, where licensed and in scope.

Out of scope unless separately approved: a formal SOC 2 examination, penetration testing, production changes without authorisation, and legal determinations about retention.

## Methodology

### Phase 1 — Discovery
Collect authorised configuration and inventory information, document the baseline, validate observations, and create a findings register. See [Phase 1](phase1-discovery/README.md).

### Phase 2 — Remediation planning
Prioritise risks, define recommended actions, dependencies, owners, acceptance criteria and control mappings. See [Phase 2](phase2-plan/README.md).

### Phase 3 — Execution and validation
Record approved changes, implementation dates, change references, test results, rollback plans and evidence. Do not mark an action complete until validation evidence is attached. See [Phase 3](phase3-execution/README.md).

## Risk rating approach

- **Critical:** Immediate, material exposure requiring urgent containment and escalation.
- **High:** Significant security or governance weakness requiring prioritised remediation.
- **Medium:** Meaningful weakness with a manageable exposure or compensating controls.
- **Low:** Improvement opportunity or limited-impact issue.

Each finding should include evidence, impact, likelihood, owner, recommended action and validation method. Severity should be justified rather than inferred from the category alone.

## Repository structure

```text
m365-governance-audit/
├── README.md
├── phase1-discovery/
│   ├── README.md
│   ├── exports/
│   └── dashboard/
├── phase2-plan/
│   ├── README.md
│   ├── soc2-control-mapping.md
│   └── decision-register.md
├── phase3-execution/
│   ├── README.md
│   ├── screenshots/
│   └── logic-app/
├── diagrams/
│   ├── source/
│   └── exports/
└── templates/
```

## Tools and technologies

Expected tools may include Microsoft 365 admin centre, Microsoft Entra admin centre, Microsoft Graph PowerShell, Exchange Online PowerShell, Teams and SharePoint admin centres, Microsoft Purview, Excel/Power BI and diagrams.net. List only tools actually used in the final project record, with versions or modules where relevant.

## Evidence and data handling

- Use synthetic or irreversibly anonymised sample data in this portfolio.
- Never commit passwords, tokens, secrets, private keys, connection strings or production personal data.
- Review screenshots for tenant names, email addresses, IDs, URLs and other sensitive details before upload.
- Keep raw production exports outside this repository unless explicitly authorised and securely sanitised.
- Record evidence references and validation outcomes; do not fabricate screenshots, exports, approvals or change records.

## Project deliverables

- Discovery inventory and findings.
- Risk-ranked remediation plan.
- SOC 2 TSC mapping with rationale and evidence expectations.
- Decision register and change log.
- Sanitised implementation and validation evidence.
- Architecture and workflow diagrams.
- Lessons learned and final recommendations.

## Limitations

Mercer Logistics Technologies is a fictional case study. Initial counts are scenario data. This repository is a project portfolio and does not represent an independent audit opinion, a SOC 2 report, or certification. The final report must distinguish scenario assumptions, verified observations, recommendations and completed actions.

## Author

**GitHub:** [@oyemi1136](https://github.com/oyemi1136)

---
*Documentation should be updated as evidence is validated and project decisions are approved.*
