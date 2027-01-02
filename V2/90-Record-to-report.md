# UC-90 · Record to report

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | GL accountant |
| Required evidence | Period and source totals. Read the authorized revision of general ledger and subledgers. |
| Decision | Every control reconciled and approved? |
| On success | Lock period and publish statement revision. Deliver **signed balances and cutoff** to Financial reporting. |
| On exception | Assign unexplained differences to owners. Route to Controller. |
| Completion evidence | Close evidence linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["GL accountant"] --> U(["Record to report"])
    R["Controller"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Lock period and publish statement revision"])
    W --> D["Financial reporting"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M08.02 · Journals and reversals](../Accounts/Journals-and-reversals.md) — Accounts
2. [M08.03 · Receivables](../Accounts/Receivables.md) — Accounts
3. [M08.04 · Payables](../Accounts/Payables.md) — Accounts
4. [M10.05 · Bank reconciliation](../Treasury/Bank-reconciliation.md) — Treasury
5. [M08.06 · Currency revaluation](../Accounts/Currency-revaluation.md) — Accounts
6. [M08.07 · Intercompany and consolidation](../Accounts/Intercompany-and-consolidation.md) — Accounts
7. [M08.08 · Period close and statements](../Accounts/Period-close-and-statements.md) — Accounts
8. [M32.05 · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) — Reporting

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Period and source totals"]
    A --> B["Reconciliation"]
    B --> G{"Every control reconciled and approved?"}
    G -->|Yes| S["Lock period and publish statement revision"]
    G -->|No| H["Assign unexplained differences to owners"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Signed balances and cutoff"])
```

## ALG-90 · Decision algorithm

1. Use the same company, currency, book and cutoff for each comparison. Check journal debits and credits within every posting batch.
2. For each control account compute ledger balance less subledger balance less signed approved timing differences. Investigate per account before any consolidation.
3. Validate authorized companies and eliminate reciprocal balances only after matching. Lock subledgers before the ledger. Preserve original statements when an approved reopening creates a revised close.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as GL accountant
    participant Owner as Period close
    participant Verify as Reconciliation
    participant Next as Financial reporting
    User->>Owner: Period and source totals
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Every control reconciled and approved
        Owner->>Owner: Lock period and publish statement revision
        Owner->>Next: Signed balances and cutoff
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Assign unexplained differences to owners
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["GL accountant"] -->|"Period and source totals"| P1(["1.0 Reconciliation"])
    S1[("D1 · General ledger and subledgers")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Period close"])
    P1 -->|"Exceptions"| R["Controller"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Close evidence")]
    P2 -->|"Signed balances and cutoff"| X["Financial reporting"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **90-A · Worked outcome.** AR control 50000 versus detail 48000 yields 2000 unexplained. An opposite AP difference of 2000 cannot clear the AR exception even if group totals cancel.
- **90-B · Exception.** If a late invoice arrives after close, retain the issued report and route an open-period adjustment or an authorized reopen and reclose.
- **90-C · Isolation.** Repeat with the same reference in another tenant. Neither the original close evidence nor its totals may appear in that tenant.
- **90-D · Retry.** Redeliver the confirmed result to Financial reporting. Match the original operation reference and verify that no business effect repeats.
