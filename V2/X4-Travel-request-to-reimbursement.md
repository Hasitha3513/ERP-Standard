# UC-X4 · Travel request to reimbursement

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Employee |
| Required evidence | Travel claim and receipt evidence. Read the authorized revision of advances and card transactions. |
| Decision | Policy evidence complete and independent review recorded? |
| On success | Authorize reimbursement or recovery. Deliver **approved net settlement** to Treasury. |
| On exception | Return disputed lines with reasons. Route to Expense reviewer. |
| Completion evidence | Expense settlements linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Employee"] --> U(["Travel request to reimbursement"])
    R["Expense reviewer"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Authorize reimbursement or recovery"])
    W --> D["Treasury"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M13.01 · Travel and advances](../Expenses/Travel-and-advances.md) — Expenses
2. [M13.02 · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md) — Expenses
3. [M05.01 · Attachments and versions](../Documents/Attachments-and-versions.md) — Documents
4. [M13.04 · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) — Expenses
5. [M04.02 · Approval inbox](../Workflow/Approval-inbox.md) — Workflow
6. [M13.03 · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md) — Expenses
7. [M10.03 · Payment batches](../Treasury/Payment-batches.md) — Treasury

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Travel claim and receipt evidence"]
    A --> B["Claim validation"]
    B --> G{"Policy evidence complete and independent review recorded?"}
    G -->|Yes| S["Authorize reimbursement or recovery"]
    G -->|No| H["Return disputed lines with reasons"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Approved net settlement"])
```

## ALG-X4 · Decision algorithm

1. Verify claimant, trip dates and approved limits. Group duplicate receipts by supplier, date, amount and reference for review. Avoid rejecting genuinely distinct purchases based on amount alone.
2. Separate company-paid card expenses from employee-funded items. Outstanding advance equals issued less earlier applications and verified returns.
3. Settlement equals approved employee-funded cost minus remaining advance. Pay positive values and record recovery of negative values. Prevent simultaneous advance applications.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Employee
    participant Owner as Expense desk
    participant Verify as Claim validation
    participant Next as Treasury
    User->>Owner: Travel claim and receipt evidence
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Policy evidence complete and independent review recorded
        Owner->>Owner: Authorize reimbursement or recovery
        Owner->>Next: Approved net settlement
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Return disputed lines with reasons
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Employee"] -->|"Travel claim and receipt evidence"| P1(["1.0 Claim validation"])
    S1[("D1 · Advances and card transactions")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Expense desk"])
    P1 -->|"Exceptions"| R["Expense reviewer"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Expense settlements")]
    P2 -->|"Approved net settlement"| X["Treasury"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **X4-A · Worked outcome.** Approved cost 12500 includes a 2000 company card item. Of 12000 advanced, 1000 was already returned. Employee-funded cost 10500 less outstanding 11000 leaves 500 recoverable.
- **X4-B · Exception.** A matching corporate card line cannot be reimbursed through a second cash claim. Keep an appeal linked to the original receipt.
- **X4-C · Isolation.** Repeat with the same reference in another tenant. Neither the original expense settlements nor its totals may appear in that tenant.
- **X4-D · Retry.** Redeliver the confirmed result to Treasury. Match the original operation reference and verify that no business effect repeats.
