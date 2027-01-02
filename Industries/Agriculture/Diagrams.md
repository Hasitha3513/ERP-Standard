# I08 · Agriculture process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Field harvest))
    Crop cycle
      block
      crop
      season
      area
    Weigh ticket
      ticket
      gross kg
      tare kg
      crew
    Grading
      grade
      accepted kg
      loss kg
      batch
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Field clerk"] --> P(["Assign field work to a growing cycle"])
    U --> T(["Calculate collected net weight"])
    R["Estate manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify grading"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Crop cycle"]) --> A["Assign field work to a growing cycle"]
    A --> B["Calculate collected net weight"]
    B --> C["Reconcile saleable weight with intake"]
    C --> G{"Is the full net weight classified?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Estate manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Field clerk
    participant S as Crop cycle
    participant V as Weigh ticket
    participant F as Grading
    actor R as Estate manager
    U->>S: Assign field work to a growing cycle
    S->>V: Validated crop cycle reference
    V->>V: Calculate collected net weight
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate grading proposal
    alt Is the full net weight classified
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Field clerk"] -->|"block, crop, season, area"| A(["1 · Crop cycle"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Weigh ticket"])
    U -->|"ticket, gross kg, tare kg, crew"| B
    B -->|Evaluated evidence| C(["3 · Grading"])
    C -->|Exception details| R["Estate manager"]
    R -->|Decision evidence| C
    C -->|"grade, accepted kg, loss kg, batch"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Yield per hectare"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify crop cycle
    Checked --> Proposed: Review weigh ticket
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept grading
    Confirmed --> Reconciled: Verify yield per hectare
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
