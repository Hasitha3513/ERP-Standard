# I27 · Water process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((District water accounting))
    Zone register
      district
      inlet meter
      outlet meter
      period
    Consumption aggregation
      connection
      verified volume
      adjustment
      unit
    District variance
      inflow
      billed
      authorized unbilled
      storage change
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Meter analyst"] --> P(["Define a consistent measurement boundary"])
    U --> T(["Normalize verified consumption to one unit"])
    R["District manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify district variance"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Zone register"]) --> A["Define a consistent measurement boundary"]
    A --> B["Normalize verified consumption to one unit"]
    B --> C["Compare accounted use and supply"]
    C --> G{"Are all readings on the same basis?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with District manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Meter analyst
    participant S as Zone register
    participant V as Consumption aggregation
    participant F as District variance
    actor R as District manager
    U->>S: Define a consistent measurement boundary
    S->>V: Validated zone register reference
    V->>V: Normalize verified consumption to one unit
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate district variance proposal
    alt Are all readings on the same basis
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Meter analyst"] -->|"district, inlet meter, outlet meter, period"| A(["1 · Zone register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Consumption aggregation"])
    U -->|"connection, verified volume, adjustment, unit"| B
    B -->|Evaluated evidence| C(["3 · District variance"])
    C -->|Exception details| R["District manager"]
    R -->|Decision evidence| C
    C -->|"inflow, billed, authorized unbilled, storage change"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Unexplained inflow share"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify zone register
    Checked --> Proposed: Review consumption aggregation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept district variance
    Confirmed --> Reconciled: Verify unexplained inflow share
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
