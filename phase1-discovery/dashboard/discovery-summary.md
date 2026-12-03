# Phase 1 discovery summary

**Project:** Christtech Microsoft 365 Governance Audit & Remediation  
**Project team:** Group 3  
**Reporting date:** 30 November 2026  
**Source:** Final project report supplied for portfolio documentation

## Discovery snapshot

| Area | Reported baseline | Interpretation |
|---|---:|---|
| User accounts | 239 | Tenant account count before remediation |
| Microsoft Teams | 12 | All had owners; no ownerless Teams identified |
| SharePoint storage | 20.25 GB | Reported storage used at discovery |
| B2B guest accounts | 4 | Reviewed for continued access need |
| Custom app registrations | 0 | No custom app registrations reported |
| Exchange mailboxes | 104 | 18 associated with users confirmed inactive |
| Global Administrators | 5 | Standing assignments at discovery |

## Priority findings

1. Review the 12 Teams and determine whether each should be retained, archived or deleted.
2. Validate the business need for all four B2B guest accounts.
3. Review 18 inactive-user mailboxes and associated licences, observing retention and approval requirements.
4. Reduce standing privileged access through an appropriate Privileged Identity Management (PIM) design.

## Interpretation and limitations

- These values are transcribed from the final project report; original discovery CSV exports were not supplied to this repository.
- This Markdown summary is a portfolio documentation artefact, not a live Power BI dashboard or an independently validated tenant export.
- The project report states that no screenshots were captured during execution.
- Do not infer individual user records, account identities or other row-level data from these aggregate figures.

## Related documentation

- [Phase 1 discovery overview](../README.md)
- [Discovery exports and evidence handling](../exports/README.md)
- [Project dashboard](../../../reports/project-dashboard.md)
