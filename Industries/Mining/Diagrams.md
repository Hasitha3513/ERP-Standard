# I30 · Mining and quarrying process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Quarry dispatch))
    Haul register
      vehicle
      source zone
      material grade
      ticket
    Weighbridge pair
      ticket
      loaded mass
      tare
      unit
    Stockpile issue
      stockpile
      net tonnes
      consignee
      delivery
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Weighbridge clerk"] --> P(["Identify the approved commercial load"])
    U --> T(["Pair verified weighings for one vehicle"])
    R["Dispatch manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify stockpile issue"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Haul register"]) --> A["Identify the approved commercial load"]
    A --> B["Pair verified weighings for one vehicle"]
    B --> C["Reconcile dispatched weight to stock movement"]
    C --> G{"Is the paired weight valid and available?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Dispatch manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Weighbridge clerk
    participant S as Haul register
    participant V as Weighbridge pair
    participant F as Stockpile issue
    actor R as Dispatch manager
    U->>S: Identify the approved commercial load
    S->>V: Validated haul register reference
    V->>V: Pair verified weighings for one vehicle
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate stockpile issue proposal
    alt Is the paired weight valid and available
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Weighbridge clerk"] -->|"vehicle, source zone, material grade, ticket"| A(["1 · Haul register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Weighbridge pair"])
    U -->|"ticket, loaded mass, tare, unit"| B
    B -->|Evaluated evidence| C(["3 · Stockpile issue"])
    C -->|Exception details| R["Dispatch manager"]
    R -->|Decision evidence| C
    C -->|"stockpile, net tonnes, consignee, delivery"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Scale discrepancy"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify haul register
    Checked --> Proposed: Review weighbridge pair
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept stockpile issue
    Confirmed --> Reconciled: Verify scale discrepancy
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
