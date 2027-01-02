# I07 · Hotels and resorts process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Hotel stay))
    Room inventory
      room
      arrival
      departure
      block
    Guest folio
      stay
      night
      room charge
      outlet reference
    Night audit
      business date
      deposit
      settlement
      room status
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Front desk agent"] --> P(["Reserve eligible room nights"])
    U --> T(["Route accepted outlet charges to the folio"])
    R["Night auditor"] --> X(["Review disputed evidence"])
    R --> C(["Verify night audit"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Room inventory"]) --> A["Reserve eligible room nights"]
    A --> B["Route accepted outlet charges to the folio"]
    B --> C["Balance folio and notify housekeeping"]
    C --> G{"Are all room nights and outlet charges accounted for?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Night auditor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Front desk agent
    participant S as Room inventory
    participant V as Guest folio
    participant F as Night audit
    actor R as Night auditor
    U->>S: Reserve eligible room nights
    S->>V: Validated room inventory reference
    V->>V: Route accepted outlet charges to the folio
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate night audit proposal
    alt Are all room nights and outlet charges accounted for
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Front desk agent"] -->|"room, arrival, departure, block"| A(["1 · Room inventory"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Guest folio"])
    U -->|"stay, night, room charge, outlet reference"| B
    B -->|Evaluated evidence| C(["3 · Night audit"])
    C -->|Exception details| R["Night auditor"]
    R -->|Decision evidence| C
    C -->|"business date, deposit, settlement, room status"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Room occupancy"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify room inventory
    Checked --> Proposed: Review guest folio
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept night audit
    Confirmed --> Reconciled: Verify room occupancy
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
