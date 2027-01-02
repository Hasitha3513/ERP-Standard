# UC-70 · Plan to produce

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Production planner |
| Required evidence | Released demand and recipe. Read the authorized revision of bom and stock. |
| Decision | Materials and capacity feasible? |
| On success | Release job and reconcile output. Deliver **accepted output and wip allocation** to Inventory costing. |
| On exception | Request shortage or reschedule job. Route to Production supervisor. |
| Completion evidence | Production batches linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Production planner"] --> U(["Plan to produce"])
    R["Production supervisor"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release job and reconcile output"])
    W --> D["Inventory costing"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M35.02 · Sales and operations planning](../Planning/Sales-and-operations-planning.md) — Planning
2. [M26.01 · Demand and MRP](../Manufacturing/Demand-and-MRP.md) — Manufacturing
3. [M26.02 · Bills of materials](../Manufacturing/Bills-of-materials.md) — Manufacturing
4. [M26.08 · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md) — Manufacturing
5. [M26.04 · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) — Manufacturing
6. [M26.05 · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md) — Manufacturing
7. [M27.02 · Inspections](../Quality/Inspections.md) — Quality
8. [M26.07 · WIP and production costing](../Manufacturing/WIP-and-production-costing.md) — Manufacturing

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Released demand and recipe"]
    A --> B["Material planning"]
    B --> G{"Materials and capacity feasible?"}
    G -->|Yes| S["Release job and reconcile output"]
    G -->|No| H["Request shortage or reschedule job"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Accepted output and WIP allocation"])
```

## ALG-70 · Decision algorithm

1. Resolve the effective BOM, detect cycles and process parents before children. For each item aggregate demand from all parents before netting shared stock once.
2. For each batch multiply planned runs by component quantity. Deduct eligible stock and firm receipts, include any agreed buffer once, then round positive purchases up to the order multiple.
3. Reserve setup and runtime outside downtime. Confirm actual inputs, rework, scrap and accepted outputs. Reconcile opening WIP plus costs less completed transfers and approved losses to closing WIP.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Production planner
    participant Owner as Production
    participant Verify as Material planning
    participant Next as Inventory costing
    User->>Owner: Released demand and recipe
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Materials and capacity feasible
        Owner->>Owner: Release job and reconcile output
        Owner->>Next: Accepted output and WIP allocation
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Request shortage or reschedule job
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Production planner"] -->|"Released demand and recipe"| P1(["1.0 Material planning"])
    S1[("D1 · BOM and stock")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Production"])
    P1 -->|"Exceptions"| R["Production supervisor"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Production batches")]
    P2 -->|"Accepted output and WIP allocation"| X["Inventory costing"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **70-A · Worked outcome.** Ten units need two components each. Twelve free units leave eight to procure. Twenty consumed at 100 plus 500 conversion cost produce ten good units at 250 each with zero ending WIP.
- **70-B · Exception.** A failed lot cannot become saleable. Retain its costs in the approved rework or loss path. Never divide by zero good output.
- **70-C · Isolation.** Repeat with the same reference in another tenant. Neither the original production batches nor its totals may appear in that tenant.
- **70-D · Retry.** Redeliver the confirmed result to Inventory costing. Match the original operation reference and verify that no business effect repeats.
