# Phase 3 — Execution, Change Control and Validation

## Purpose

Record approved remediation activities and demonstrate whether each change achieved its intended outcome. This phase is evidence-driven: planned work must not be described as implemented until the change and its validation are documented.

## Change-control requirements

Before each production change, document:

1. Finding ID and approved remediation action.
2. Change owner, approver and change/ticket reference.
3. Scope, affected services and users.
4. Risk and impact assessment.
5. Implementation steps and maintenance window.
6. Pre-change state and backup/export where appropriate.
7. Test plan and success criteria.
8. Rollback procedure and decision point.
9. User communication.
10. Implementation result, timestamp and evidence.
11. Post-change validation and reviewer sign-off.

## Workstream evidence

### 01 — Privileged access
Capture the approved role review, current and resulting assignments, PIM configuration, activation test and emergency-access considerations. Mask identities and tenant identifiers.

### 02 — Mailboxes
Document the approved offboarding decision, retention/legal-hold review, mailbox state, delegate/access changes and validation. Never delete or convert mailboxes based only on an inactive employment assumption.

### 03 — Teams
Record owner outreach, business response, lifecycle decision, approval and archive/delete action. Preserve required records.

### 04 — Guests
Record sponsor and business-need review, approval, access decision and validation. Do not revoke access solely because a guest appears old or inactive.

### 05 — Preventive controls
Capture approved policies, configuration, pilot scope, test results, exceptions, user communications and monitoring arrangements.

## Change log

Use `change-log.csv` to record each change. Keep one row per change and reference evidence by relative repository path or an approved ticket reference.

## Logic App

Store an export of a Logic App workflow in `logic-app/` only if one was actually developed and approved for this project. Remove connection secrets, credentials, tenant-specific IDs and sensitive parameters. A workflow definition file should be accompanied by a README describing its purpose, triggers, actions, permissions, error handling and testing. Do not upload a placeholder as if it were a deployed workflow.

## Screenshot standards

- Sanitise tenant names, email addresses, object IDs and sensitive URLs.
- Include capture date and a short explanation in the filename or adjacent evidence log.
- Capture enough context to show the setting and result without exposing unrelated information.
- Keep original production evidence in the approved secure evidence store; publish only approved sanitised copies.

## Validation and closure

A change may be marked complete only when:
- The approved change was implemented.
- The resulting configuration was checked.
- Success criteria were met or exceptions recorded.
- Evidence is stored and referenced.
- Rollback or remediation of failed outcomes is documented.
- An appropriate reviewer has accepted the result.

**Current status:** Execution evidence has not yet been supplied in this repository. Populate the change log and evidence folders only with genuine, approved records.
