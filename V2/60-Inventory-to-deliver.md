# UC-60 · Inventory to deliver

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Dispatcher |
| Required evidence | Manifest and stop evidence. Read the authorized revision of reservations and scans. |
| Decision | All units and collections accounted for? |
| On success | Confirm accepted units and route returns. Deliver **delivery outcomes by order line** to Sales fulfilment. |
| On exception | Open shortage or cash investigation. Route to Warehouse supervisor. |
| Completion evidence | Custody events linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Dispatcher"] --> U(["Inventory to deliver"])
    R["Warehouse supervisor"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Confirm accepted units and route returns"])
    W --> D["Sales fulfilment"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M22.03 · Reservations](../Inventory/Reservations.md) — Inventory
2. [M23.04 · Picking waves](../Warehouse/Picking-waves.md) — Warehouse
3. [M23.05 · Packing and staging](../Warehouse/Packing-and-staging.md) — Warehouse
4. [M24.04 · Trips and load manifests](../Transport/Trips-and-load-manifests.md) — Transport
5. [M24.05 · Proof of delivery](../Transport/Proof-of-delivery.md) — Transport
6. [M24.07 · Cash on delivery](../Transport/Cash-on-delivery.md) — Transport
7. [M22.02 · Stock ledger](../Inventory/Stock-ledger.md) — Inventory

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Manifest and stop evidence"]
    A --> B["Stock and custody"]
    B --> G{"All units and collections accounted for?"}
    G -->|Yes| S["Confirm accepted units and route returns"]
    G -->|No| H["Open shortage or cash investigation"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Delivery outcomes by order line"])
```

## ALG-60 · Decision algorithm

1. Filter eligible unexpired lots and order them by earliest expiry, then receipt time and stable lot ID. Untracked expiry sorts last where policy allows it.
2. Allocate no more than remaining need and usable free quantity per lot. Confirm reservations atomically. Move loaded goods into transit once.
3. Balance loaded units against accepted, returned, authorized losses and still in transit. Calculate verified cash handover independently. Complete trips only after both checks pass.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Dispatcher
    participant Owner as Dispatch
    participant Verify as Stock and custody
    participant Next as Sales fulfilment
    User->>Owner: Manifest and stop evidence
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt All units and collections accounted for
        Owner->>Owner: Confirm accepted units and route returns
        Owner->>Next: Delivery outcomes by order line
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Open shortage or cash investigation
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Dispatcher"] -->|"Manifest and stop evidence"| P1(["1.0 Stock and custody"])
    S1[("D1 · Reservations and scans")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Dispatch"])
    P1 -->|"Exceptions"| R["Warehouse supervisor"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Custody events")]
    P2 -->|"Delivery outcomes by order line"| X["Sales fulfilment"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **60-A · Worked outcome.** Load 20, accept 17, refuse 2 and damage 1. Return 3 with 1 blocked. At 500 per accepted item, handover of 8000 leaves 500 unresolved.
- **60-B · Exception.** Record a verified partial acceptance once even if trip closure is blocked. A second offline sync cannot repeat the invoice or cash receipt.
- **60-C · Isolation.** Repeat with the same reference in another tenant. Neither the original custody events nor its totals may appear in that tenant.
- **60-D · Retry.** Redeliver the confirmed result to Sales fulfilment. Match the original operation reference and verify that no business effect repeats.
