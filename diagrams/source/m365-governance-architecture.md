# Christtech Microsoft 365 Governance Architecture

**Purpose:** Portfolio-level view of the Microsoft 365 services reviewed and the governance audit/remediation workflow.  
**Project:** Christtech Microsoft 365 Governance Audit & Remediation  
**Reporting date:** 30 November 2026  
**Scope:** Microsoft Teams, SharePoint Online, Exchange Online and Microsoft Entra ID.

> This is a conceptual architecture and workflow diagram based on the project report. It is not a tenant configuration export or a record of exact network/service dependencies. No tenant identifiers or personal data are included.

## Architecture and audit workflow

```mermaid
flowchart TB
    subgraph ADMIN["Microsoft 365 administration portals"]
        M365["Microsoft 365 admin center"]
        TEAMS["Teams admin center"]
        SPO["SharePoint admin center"]
        EXO["Exchange admin center"]
        ENTRA["Microsoft Entra admin center"]
    end

    subgraph SERVICES["Christtech Microsoft 365 workloads reviewed"]
        T["Microsoft Teams\n12 reviewed"]
        S["SharePoint Online\n20.25 GB at discovery"]
        E["Exchange Online\n104 mailboxes reviewed"]
        I["Microsoft Entra ID\n239 user accounts at discovery"]
    end

    M365 --> T
    M365 --> S
    M365 --> E
    M365 --> I
    TEAMS --> T
    SPO --> S
    EXO --> E
    ENTRA --> I

    T <-->|"Team-connected sites and files"| S
    E -->|"Mailbox and licence review"| AUDIT
    I -->|"Users, guests and privileged roles"| AUDIT
    T -->|"Team lifecycle review"| AUDIT
    S -->|"Storage and site review"| AUDIT

    subgraph GOVERNANCE["Governance audit and remediation lifecycle"]
        AUDIT["1. Discover and assess"]
        PLAN["2. Prioritise and plan"]
        APPROVE["3. Review / authorise changes"]
        CHANGE["4. Execute remediation"]
        VALIDATE["5. Validate and document results"]
        AUDIT --> PLAN --> APPROVE --> CHANGE --> VALIDATE
    end

    subgraph RESULTS["Reported project outcomes"]
        R1["Teams: 4 archived, 5 deleted, 3 retained"]
        R2["Guests: 4 removed"]
        R3["Inactive users: 17 of 18 completed"]
        R4["Global Admins: 5 remain standing"]
        VALIDATE --> R1
        VALIDATE --> R2
        VALIDATE --> R3
        VALIDATE --> R4
    end

    subgraph FUTURE["Recommended follow-up — not completed in this project cycle"]
        F1["Complete PIM eligible assignments"]
        F2["Sensitivity labels and Teams DLP"]
        F3["Group creation and expiration controls"]
        F4["Quarterly guest access reviews"]
        F5["Global Administrator assignment alerts"]
    end

    R4 -.-> F1
    VALIDATE -.-> F2
    VALIDATE -.-> F3
    VALIDATE -.-> F4
    VALIDATE -.-> F5
```

## How to read the diagram

- **Administration portals** are the interfaces listed in the project report as tools used for review and administration.
- **Workloads** show the Microsoft 365 services included in scope.
- **Governance lifecycle** represents the project's discovery, planning, execution and validation approach.
- **Reported outcomes** distinguish completed cleanup from the incomplete inactive-user task and the PIM work that was not applied.
- **Recommended follow-up** items are future improvements, not controls claimed as implemented.

## Important project status

- Four Teams were archived, five deleted and three retained.
- All four identified guest accounts were removed.
- Seventeen of 18 inactive-user mailbox/licence cleanup actions were completed; one remained outstanding.
- All five Global Administrators remained standing assignments because the planned PIM change could not be completed.
- Screenshots were not captured during execution. Any evidence collected afterwards should be labelled retrospective.

## Evidence and confidentiality

Do not add production tenant IDs, user names, email addresses, object IDs, credentials, tokens or unredacted administrative screenshots to this diagram. Only publish sanitised materials approved for portfolio use.
