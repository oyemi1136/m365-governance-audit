# SOC 2 Control Mapping — As Reported

## Purpose and limitation

The project report contains an indicative mapping of completed and planned Microsoft 365 governance actions to SOC 2 criteria. This file preserves that mapping. It is not an auditor's opinion, proof of compliance or a SOC 2 attestation report. Confirm criterion applicability and control wording with the organisation's auditor.

## Mapping from the project report

| Action | SOC 2 criterion stated in report | Reported status |
|---|---|---|
| Remove inactive users and their licences | CC6.2 — remove access when no longer authorised | 17 of 18 done |
| Remove guest accounts | CC6.2 and CC6.3 — only authorised external access | Done |
| Archive and delete unused Teams | CC6.1 and C1.2 — protect and dispose of information | Done |
| Move Global Administrators to PIM-eligible | CC6.3 — least privilege | Not completed |
| Quarterly guest access review | CC6.2 and CC6.3 — periodic access review | Not done |
| Sensitivity labels and DLP | C1.1 — identify and protect confidential information | Not done |
| Alert on new Global Administrator assignment | CC7.2 — monitor for anomalies | Not done |

## Interpretation

- The removal of 17 inactive-user accounts/licences was partially completed against the planned 18.
- Guest removal and Teams lifecycle actions were reported as completed.
- The PIM action was not completed, so standing Global Administrator access remains an open issue.
- Quarterly guest access reviews, sensitivity labels, DLP and Global Administrator assignment alerts were not implemented in this cycle.

A control mapping indicates a potential relationship between an activity and a criterion; it does not establish that a control is suitably designed or operating effectively over an examination period.

## Evidence expectations

Where authorised, retain:
- Admin audit logs and before/after inventory records.
- Approved leaver and guest-access decisions.
- Teams archive/delete records and owner confirmations.
- Privileged role assignment exports and PIM configuration/activation tests.
- Approved information-classification, DLP and monitoring policies, plus test results.

The report notes that execution screenshots were not captured. Do not claim screenshots exist for this cycle. Use available audit logs and current admin-center lists to verify outcomes.
