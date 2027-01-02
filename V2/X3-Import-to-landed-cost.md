# UC-X3 · Import to landed cost

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Trade coordinator |
| Required evidence | Freight charge and receipt references. Read the authorized revision of shipment documents. |
| Decision | Eligible receipts and allocation basis verified? |
| On success | Allocate residual and post cost adjustment. Deliver **cost shares by receipt** to Inventory valuation. |
| On exception | Hold missing evidence or zero driver. Route to Cost accountant. |
| Completion evidence | Landed charge allocations linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Trade coordinator"] --> U(["Import to landed cost"])
    R["Cost accountant"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Allocate residual and post cost adjustment"])
    W --> D["Inventory valuation"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M30.01 · Shipments and tracking](../Trade/Shipments-and-tracking.md) — Trade
2. [M30.03 · Customs and duties](../Trade/Customs-and-duties.md) — Trade
3. [M30.05 · Document discrepancies](../Trade/Document-discrepancies.md) — Trade
4. [M21.06 · Goods receipts](../Procurement/Goods-receipts.md) — Procurement
5. [M30.04 · Landed costs](../Trade/Landed-costs.md) — Trade
6. [M22.05 · Costing and valuation](../Inventory/Costing-and-valuation.md) — Inventory
7. [M08.02 · Journals and reversals](../Accounts/Journals-and-reversals.md) — Accounts

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Freight charge and receipt references"]
    A --> B["Shipment reconciliation"]
    B --> G{"Eligible receipts and allocation basis verified?"}
    G -->|Yes| S["Allocate residual and post cost adjustment"]
    G -->|No| H["Hold missing evidence or zero driver"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Cost shares by receipt"])
```

## ALG-X3 · Decision algorithm

1. Resolve eligible nonduplicated charges and approved conversion date. Convert to functional currency once. Select the approved weight, volume or value driver.
2. For a nonnegative charge in minor units compute each exact proportional share. Take whole units downward then distribute leftover units by largest fractional remainder with stable receipt ID as tie breaker. For credits allocate the absolute amount and restore its sign.
3. Split shares between sold and remaining stock under the approved costing policy. Reconcile the sum of final shares to the original converted amount.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Trade coordinator
    participant Owner as Trade costing
    participant Verify as Shipment reconciliation
    participant Next as Inventory valuation
    User->>Owner: Freight charge and receipt references
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Eligible receipts and allocation basis verified
        Owner->>Owner: Allocate residual and post cost adjustment
        Owner->>Next: Cost shares by receipt
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold missing evidence or zero driver
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Trade coordinator"] -->|"Freight charge and receipt references"| P1(["1.0 Shipment reconciliation"])
    S1[("D1 · Shipment documents")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Trade costing"])
    P1 -->|"Exceptions"| R["Cost accountant"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Landed charge allocations")]
    P2 -->|"Cost shares by receipt"| X["Inventory valuation"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **X3-A · Worked outcome.** 10000 minor units divided equally across three receipts yield 3334, 3333 and 3333. The smallest eligible receipt ID breaks the tie.
- **X3-B · Exception.** Reject a zero total denominator. A corrected charge reverses or adjusts the prior allocation without reapplying the original fee.
- **X3-C · Isolation.** Repeat with the same reference in another tenant. Neither the original landed charge allocations nor its totals may appear in that tenant.
- **X3-D · Retry.** Redeliver the confirmed result to Inventory valuation. Match the original operation reference and verify that no business effect repeats.
