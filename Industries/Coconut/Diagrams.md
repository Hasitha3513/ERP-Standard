# I44 · Coconut plantations process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Harvest and grading))
    Harvest lots
      estate block
      count
      date
      crew
    Grade allocation
      lot
      grade
      selected count
      rejects
    Buyer packing
      grade
      pack size
      packs
      loose count
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Harvest supervisor"] --> P(["Capture full harvested count"])
    U --> T(["Separate sale grades and processing inputs"])
    R["Trade manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify buyer packing"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Harvest lots"]) --> A["Capture full harvested count"]
    A --> B["Separate sale grades and processing inputs"]
    B --> C["Confirm whole packs and residual inventory"]
    C --> G{"Does every harvested unit have one disposition?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Trade manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Harvest supervisor
    participant S as Harvest lots
    participant V as Grade allocation
    participant F as Buyer packing
    actor R as Trade manager
    U->>S: Capture full harvested count
    S->>V: Validated harvest lots reference
    V->>V: Separate sale grades and processing inputs
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate buyer packing proposal
    alt Does every harvested unit have one disposition
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Harvest supervisor"] -->|"estate block, count, date, crew"| A(["1 · Harvest lots"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Grade allocation"])
    U -->|"lot, grade, selected count, rejects"| B
    B -->|Evaluated evidence| C(["3 · Buyer packing"])
    C -->|Exception details| R["Trade manager"]
    R -->|Decision evidence| C
    C -->|"grade, pack size, packs, loose count"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Whole-pack utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify harvest lots
    Checked --> Proposed: Review grade allocation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept buyer packing
    Confirmed --> Reconciled: Verify whole-pack utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
