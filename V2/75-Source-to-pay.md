# UC-75 · Source to pay

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | AP clerk |
| Required evidence | Purchase order and supplier bill. Read the authorized revision of accepted receipt lines. |
| Decision | Quantity and price within approved limits? |
| On success | Post matched payable and authorize payment. Deliver **approved settlement instruction** to Treasury. |
| On exception | Hold bill and request corrected evidence. Route to Payment releaser. |
| Completion evidence | Payable register linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["AP clerk"] --> U(["Source to pay"])
    R["Payment releaser"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Post matched payable and authorize payment"])
    W --> D["Treasury"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M21.01 · Purchase requisitions](../Procurement/Purchase-requisitions.md) — Procurement
2. [M11.02 · Reservations and commitments](../Budgeting/Reservations-and-commitments.md) — Budgeting
3. [M21.03 · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md) — Procurement
4. [M21.05 · Purchase orders](../Procurement/Purchase-orders.md) — Procurement
5. [M21.06 · Goods receipts](../Procurement/Goods-receipts.md) — Procurement
6. [M21.08 · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md) — Procurement
7. [M08.04 · Payables](../Accounts/Payables.md) — Accounts
8. [M10.03 · Payment batches](../Treasury/Payment-batches.md) — Treasury
9. [M10.05 · Bank reconciliation](../Treasury/Bank-reconciliation.md) — Treasury

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Purchase order and supplier bill"]
    A --> B["Receipt matching"]
    B --> G{"Quantity and price within approved limits?"}
    G -->|Yes| S["Post matched payable and authorize payment"]
    G -->|No| H["Hold bill and request corrected evidence"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Approved settlement instruction"])
```

## ALG-75 · Decision algorithm

1. Approve demand and reserve budget. Compare supplier terms in one currency and base unit. Record physical receipt separately from accepted quantity.
2. For each order line compute eligible quantity as accepted less reversed receipts and prior net matches. Compare quantity, price and tax independently under the selected tolerance policy.
3. With whole-bill hold, release nothing until discrepancies clear. Deduct applicable advances and credits once. Reconcile confirmed payments and remaining payable against the statement.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as AP clerk
    participant Owner as Purchasing
    participant Verify as Receipt matching
    participant Next as Treasury
    User->>Owner: Purchase order and supplier bill
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Quantity and price within approved limits
        Owner->>Owner: Post matched payable and authorize payment
        Owner->>Next: Approved settlement instruction
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold bill and request corrected evidence
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["AP clerk"] -->|"Purchase order and supplier bill"| P1(["1.0 Receipt matching"])
    S1[("D1 · Accepted receipt lines")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Purchasing"])
    P1 -->|"Exceptions"| R["Payment releaser"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Payable register")]
    P2 -->|"Approved settlement instruction"| X["Treasury"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **75-A · Worked outcome.** Order ten at 600. Accept eight. Hold the bill for ten. A corrected bill for eight totals 4800. Paying 3000 leaves 1800 outstanding and two units on order.
- **75-B · Exception.** A changed beneficiary cancels release authority. If a transfer times out, query the bank before any retry. Keep the receipt even when billing is disputed.
- **75-C · Isolation.** Repeat with the same reference in another tenant. Neither the original payable register nor its totals may appear in that tenant.
- **75-D · Retry.** Redeliver the confirmed result to Treasury. Match the original operation reference and verify that no business effect repeats.
