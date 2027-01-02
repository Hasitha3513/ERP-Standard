# UC-50 · Forecast to plan

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Demand planner |
| Required evidence | Forecast and confirmed demand. Read the authorized revision of demand buckets. |
| Decision | Capacity covers net requirement? |
| On success | Release feasible supply plan. Deliver **constrained plan and residual demand** to Material planning. |
| On exception | Record shortage and seek alternative supply. Route to Operations director. |
| Completion evidence | Approved plans linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Demand planner"] --> U(["Forecast to plan"])
    R["Operations director"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release feasible supply plan"])
    W --> D["Material planning"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M35.01 · Demand forecasts](../Planning/Demand-forecasts.md) — Planning
2. [M35.02 · Sales and operations planning](../Planning/Sales-and-operations-planning.md) — Planning
3. [M35.03 · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) — Planning
4. [M35.04 · Available to promise](../Planning/Available-to-promise.md) — Planning
5. [M26.01 · Demand and MRP](../Manufacturing/Demand-and-MRP.md) — Manufacturing
6. [M22.07 · Replenishment](../Inventory/Replenishment.md) — Inventory

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Forecast and confirmed demand"]
    A --> B["Capacity review"]
    B --> G{"Capacity covers net requirement?"}
    G -->|Yes| S["Release feasible supply plan"]
    G -->|No| H["Record shortage and seek alternative supply"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Constrained plan and residual demand"])
```

## ALG-50 · Decision algorithm

1. Align SKU, location, units and period. Match orders against forecast only in the same eligible cohort. Consumed forecast cannot exceed either forecast or qualifying orders.
2. Gross demand equals forecast plus firm and independent demand less consumed forecast. Net requirement equals max of zero and gross demand plus buffer less eligible opening stock and confirmed incoming units.
3. Limit release to feasible capacity. Record unmet demand separately. Backtest frozen predictions using total absolute error divided by total actual volume. Report undefined when actual volume is zero.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Demand planner
    participant Owner as Planning
    participant Verify as Capacity review
    participant Next as Material planning
    User->>Owner: Forecast and confirmed demand
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Capacity covers net requirement
        Owner->>Owner: Release feasible supply plan
        Owner->>Next: Constrained plan and residual demand
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Record shortage and seek alternative supply
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Demand planner"] -->|"Forecast and confirmed demand"| P1(["1.0 Capacity review"])
    S1[("D1 · Demand buckets")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Planning"])
    P1 -->|"Exceptions"| R["Operations director"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Approved plans")]
    P2 -->|"Constrained plan and residual demand"| X["Material planning"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **50-A · Worked outcome.** Forecast 100 includes 60 confirmed. Independent demand 15 makes 115. Opening 10, buffer 5 and no inbound yield net 110. Capacity 90 leaves 20 unresolved.
- **50-B · Exception.** If inbound supply slips, reopen dependent promises. Do not create duplicate requirements for orders already consuming forecast.
- **50-C · Isolation.** Repeat with the same reference in another tenant. Neither the original approved plans nor its totals may appear in that tenant.
- **50-D · Retry.** Redeliver the confirmed result to Material planning. Match the original operation reference and verify that no business effect repeats.
