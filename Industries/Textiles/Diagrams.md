# I32 · Textiles process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Fabric roll accounting))
    Yarn allocation
      batch
      yarn lot
      issue
      return
    Roll inspection
      roll
      measured length
      width
      defects
    Grade release
      usable length
      grade
      roll label
      customer
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Production clerk"] --> P(["Track material by production batch"])
    U --> T(["Record defect intervals"])
    R["Mill supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify grade release"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Yarn allocation"]) --> A["Track material by production batch"]
    A --> B["Record defect intervals"]
    B --> C["Release conforming length by grade"]
    C --> G{"Are usable metres supported by inspections?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Mill supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Production clerk
    participant S as Yarn allocation
    participant V as Roll inspection
    participant F as Grade release
    actor R as Mill supervisor
    U->>S: Track material by production batch
    S->>V: Validated yarn allocation reference
    V->>V: Record defect intervals
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate grade release proposal
    alt Are usable metres supported by inspections
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Production clerk"] -->|"batch, yarn lot, issue, return"| A(["1 · Yarn allocation"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Roll inspection"])
    U -->|"roll, measured length, width, defects"| B
    B -->|Evaluated evidence| C(["3 · Grade release"])
    C -->|Exception details| R["Mill supervisor"]
    R -->|Decision evidence| C
    C -->|"usable length, grade, roll label, customer"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Grade yield"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify yarn allocation
    Checked --> Proposed: Review roll inspection
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept grade release
    Confirmed --> Reconciled: Verify grade yield
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
