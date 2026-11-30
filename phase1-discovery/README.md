# Phase 1 — Discovery and Current-State Assessment

## Purpose

Establish a documented baseline of the fictional Mercer Logistics Technologies Microsoft 365 environment, identify governance gaps and collect evidence for risk assessment.

## Scenario baseline

The case study describes a 220-person organisation that grew from approximately 30 employees over four years. The following are supplied scenario indicators and must not be represented as live tenant exports:

| Resource | Scenario count / condition |
|---|---|
| Teams | 340 with no known activity |
| B2B guests | 180; approximately half linked to former vendors |
| App registrations | 450 without owner tracking |
| Former employee mailboxes | 60 active/licensed |
| Standing Global Administrators | 15 |
| Sensitivity labels | None in the scenario baseline |
| Expiration policy | None in the scenario baseline |
| SharePoint pooled quota | 68% used |

## Audit objectives

- Identify inactive or unowned collaboration resources.
- Review external identities and their business justification.
- Assess app registration ownership and permissions.
- Identify former employee mailbox access, retention and licensing concerns.
- Review privileged role assignment practices.
- Assess information classification and lifecycle controls.
- Record SharePoint capacity and governance considerations.

## Services and collection areas

| Service | Data to collect | Review focus |
|---|---|---|
| Entra ID | Users, guests, app registrations, role assignments | Ownership, lifecycle, least privilege |
| PIM | Eligible and active role assignments, activation settings | Just-in-time access and approvals |
| Exchange Online | Mailbox status, licence and access metadata | Leaver process, retention, delegation |
| Teams | Team inventory, owners, activity metadata | Ownership and lifecycle |
| SharePoint | Site inventory, sharing and storage metrics | External sharing, capacity, lifecycle |
| Purview | Label and policy configuration | Classification and protection |

Collect only data authorised for the engagement. Record collection date, operator, source, query or method, scope, and limitations.

## Suggested export inventory

The following files are expected only when genuine, sanitised exports are available:

- `exports/teams.csv`
- `exports/guests.csv`
- `exports/mailboxes.csv`
- `exports/licences.csv`
- `exports/pim-role-assignments.csv`
- `exports/app-registrations.csv`

Do not create fabricated exports to make the repository appear complete. If the original export is unavailable, document the data requirement and mark it pending.

## Findings register template

| ID | Area | Observation | Evidence reference | Risk | Recommendation | Owner | Status |
|---|---|---|---|---|---|---|---|
| DISC-001 | Teams | 340 teams reported with no known activity in scenario | Pending | To assess | Validate activity and ownership; contact owners before archival | M365 administrator | Open |
| DISC-002 | Guests | 180 guests reported; around half associated with former vendors | Pending | To assess | Validate sponsor and business need; revoke only after approval | Identity administrator | Open |
| DISC-003 | Applications | 450 app registrations reported without owner tracking | Pending | To assess | Identify owners, review permissions and credentials | Application owners | Open |
| DISC-004 | Exchange | 60 former-employee mailboxes reported active/licensed | Pending | To assess | Validate leaver status, legal hold, retention and access | Exchange administrator | Open |
| DISC-005 | Privileged access | 15 standing Global Administrators reported | Pending | To assess | Review role necessity and move to eligible/time-bound access where appropriate | Security administrator | Open |
| DISC-006 | Information protection | No sensitivity labels or expiration policy reported | Pending | To assess | Assess classification requirements, licensing and policy design | Compliance lead | Open |
| DISC-007 | SharePoint | Pooled quota reported at 68% | Pending | To assess | Review growth trend, site usage and lifecycle | SharePoint administrator | Open |

Risk ratings must be assigned after validating exposure, likelihood, impact and existing compensating controls.

## Dashboard

Place a genuine, sanitised dashboard in `dashboard/` when available. Supported examples include Power BI (`.pbix`), Excel (`.xlsx`) or a static image (`.png`). Include the reporting date, source data period, definitions and known limitations.

## Phase exit criteria

- Scope and collection methods documented.
- Inventory sources and dates recorded.
- Findings validated or clearly marked as assumptions.
- Risk ratings justified.
- Evidence sanitised and stored securely.
- Outstanding information requests documented.

## Evidence status

**Current documentation status:** Scenario baseline documented. Original exports and dashboard have not yet been attached to this repository.
