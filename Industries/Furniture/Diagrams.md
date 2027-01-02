# I34 · Furniture process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Made-to-order furniture))
    Customer specification
      room
      dimensions
      finish
      accepted drawing
    Cut list
      component
      required length
      trim
      stock piece
    Installation
      job
      delivered pieces
      defects
      signoff
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Design adviser"] --> P(["Freeze approved dimensions and finish"])
    U --> T(["Allocate pieces to compatible stock"])
    R["Workshop manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify installation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Customer specification"]) --> A["Freeze approved dimensions and finish"]
    A --> B["Allocate pieces to compatible stock"]
    B --> C["Confirm installed components"]
    C --> G{"Does the cut plan fit eligible stock?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Workshop manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Design adviser
    participant S as Customer specification
    participant V as Cut list
    participant F as Installation
    actor R as Workshop manager
    U->>S: Freeze approved dimensions and finish
    S->>V: Validated customer specification reference
    V->>V: Allocate pieces to compatible stock
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate installation proposal
    alt Does the cut plan fit eligible stock
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Design adviser"] -->|"room, dimensions, finish, accepted drawing"| A(["1 · Customer specification"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Cut list"])
    U -->|"component, required length, trim, stock piece"| B
    B -->|Evaluated evidence| C(["3 · Installation"])
    C -->|Exception details| R["Workshop manager"]
    R -->|Decision evidence| C
    C -->|"job, delivered pieces, defects, signoff"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Offcut ratio"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify customer specification
    Checked --> Proposed: Review cut list
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept installation
    Confirmed --> Reconciled: Verify offcut ratio
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
