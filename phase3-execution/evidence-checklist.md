# Christtech Microsoft 365 Governance Audit — Evidence Checklist

**Project:** Christtech Microsoft 365 Governance Audit  
**Reporting date:** 30 November 2026  
**Environment:** Live Microsoft 365 tenant  
**Evidence status:** Screenshots and audit-log exports were not captured during the execution activities described in the report. This checklist records evidence to seek retrospectively; it does not claim that evidence has already been collected.

## Evidence collection principles

- Collect evidence only if you are authorised to access and retain it.
- Prefer read-only screenshots, configuration views, and audit-log exports that verify the reported outcome.
- Record the actual collection date and the source admin centre or audit interface.
- Do not recreate, backdate, or present a newly captured screenshot as if it was taken during the original change.
- Redact names, email addresses, tenant IDs, object IDs, IP addresses, message content, and other identifying or confidential information before adding evidence to this portfolio.
- Do not upload credentials, access tokens, secrets, raw user lists, or unredacted production exports.
- If audit events are no longer available, record that limitation rather than substituting unsupported proof.

## Evidence checklist

| ID | Activity / control | Reported result | Evidence to seek | Status |
|---|---|---|---|---|
| EV-001 | Teams review and archival | 4 Teams archived | Current Teams inventory showing archived status; available audit events for archive actions; record collection date | Not collected |
| EV-002 | Teams deletion | 5 Teams deleted | Available Microsoft 365 audit events or other authorised records showing deletion; document any remaining restore-window considerations | Not collected |
| EV-003 | Teams retained | 3 Teams retained | Current Teams inventory showing the retained Teams; redact names and identifying details | Not collected |
| EV-004 | B2B guest cleanup | 4 guest accounts removed; 0 remained in the reported result | Current guest-user inventory and available audit events for guest removals; redact all personal identifiers | Not collected |
| EV-005 | Inactive-user mailbox and licence cleanup | 17 of 18 completed; 1 outstanding | Sanitised before/after counts, shared-mailbox configuration evidence, licence-assignment evidence, and available audit events; do not expose account identities | Not collected |
| EV-006 | Privileged access / PIM | Attempted but not completed; all 5 Global Administrators remained standing assignments | Current role-assignment view and PIM configuration/status showing the outstanding condition; redact administrator identities | Not collected |
| EV-007 | SharePoint storage | 20.25 GB before; 21.26 GB after, as reported | Storage usage view with collection date and tenant identifiers removed | Not collected |
| EV-008 | Overall account counts | 239 before; 218 remaining after reported removals | Sanitised summary counts or authorised reports; do not upload user-level exports | Not collected |

## Evidence log

When evidence is collected, add one row per item. Use the actual collection date and do not imply that retrospective evidence was captured at the time of the original change.

| Evidence ID | Actual collection date | Source / admin centre | File name | Redacted? | Notes / limitation |
|---|---|---|---|---|---|
| EV-001 | Pending | Pending | Pending | Pending | No execution-time screenshot or export was captured. |
| EV-002 | Pending | Pending | Pending | Pending | Check whether relevant audit events are still available. |
| EV-003 | Pending | Pending | Pending | Pending | Current state may help corroborate retained Teams. |
| EV-004 | Pending | Pending | Pending | Pending | Check whether removal events are still available. |
| EV-005 | Pending | Pending | Pending | Pending | One of 18 inactive-user cleanups remains outstanding. |
| EV-006 | Pending | Pending | Pending | Pending | PIM change was not completed; evidence should show the actual current state. |
| EV-007 | Pending | Pending | Pending | Pending | Storage figures can change as tenant activity continues. |
| EV-008 | Pending | Pending | Pending | Pending | Use aggregate counts only. |

## Evidence limitations

The project report states that screenshots were not captured during execution. Therefore, the reported remediation outcomes are documented in the project report, but this repository currently does not contain contemporaneous screenshots or audit-log exports to independently substantiate each action.

Any evidence gathered after the reporting date must be labelled with its actual collection date and described as retrospective. Current-state evidence can corroborate a configuration or resource state, but may not prove exactly when or by whom a past action was performed.

## Outstanding work to track

1. Verify whether the remaining inactive-user mailbox/licence cleanup can be completed, following the organisation's approval and retention requirements.
2. Resolve the tenant limitation preventing PIM implementation and plan the privileged-role remediation.
3. Confirm whether the deleted Teams' restoration window is still open and whether any restoration is required.
4. Collect and sanitise any available retrospective evidence.
5. Record evidence that cannot be recovered as unavailable; do not fabricate replacement records.
