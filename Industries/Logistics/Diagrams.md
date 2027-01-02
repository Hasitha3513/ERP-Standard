# I03 · Logistics process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Consignment freight))
    Waybill
      shipper
      destination
      packages
      weight
    Load consolidation
      trip
      leg
      pickup
      delivery
    Carrier settlement
      proof
      charge basis
      fee
      invoice
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Dispatcher"] --> P(["Validate consignment and promised window"])
    U --> T(["Calculate load after every stop"])
    R["Transport manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify carrier settlement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Waybill"]) --> A["Validate consignment and promised window"]
    A --> B["Calculate load after every stop"]
    B --> C["Allocate shared carrier charges"]
    C --> G{"Does every leg fit the booked vehicle?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Transport manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Dispatcher
    participant S as Waybill
    participant V as Load consolidation
    participant F as Carrier settlement
    actor R as Transport manager
    U->>S: Validate consignment and promised window
    S->>V: Validated waybill reference
    V->>V: Calculate load after every stop
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate carrier settlement proposal
    alt Does every leg fit the booked vehicle
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Dispatcher"] -->|"shipper, destination, packages, weight"| A(["1 · Waybill"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Load consolidation"])
    U -->|"trip, leg, pickup, delivery"| B
    B -->|Evaluated evidence| C(["3 · Carrier settlement"])
    C -->|Exception details| R["Transport manager"]
    R -->|Decision evidence| C
    C -->|"proof, charge basis, fee, invoice"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · On-time consignments"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify waybill
    Checked --> Proposed: Review load consolidation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept carrier settlement
    Confirmed --> Reconciled: Verify on-time consignments
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
