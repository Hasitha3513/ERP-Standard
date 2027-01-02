# I13 · General manufacturing process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Discrete production))
    Production baseline
      item
      revision
      target
      routing
    Material netting
      component
      demand
      free stock
      inbound
    Job close
      actual issues
      output
      conversion cost
      scrap
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Production planner"] --> P(["Select the effective recipe and route"])
    U --> T(["Aggregate shared component demand"])
    R["Plant manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify job close"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Production baseline"]) --> A["Select the effective recipe and route"]
    A --> B["Aggregate shared component demand"]
    B --> C["Reconcile work in progress"]
    C --> G{"Can all material and output quantities reconcile?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Plant manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Production planner
    participant S as Production baseline
    participant V as Material netting
    participant F as Job close
    actor R as Plant manager
    U->>S: Select the effective recipe and route
    S->>V: Validated production baseline reference
    V->>V: Aggregate shared component demand
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate job close proposal
    alt Can all material and output quantities reconcile
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Production planner"] -->|"item, revision, target, routing"| A(["1 · Production baseline"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Material netting"])
    U -->|"component, demand, free stock, inbound"| B
    B -->|Evaluated evidence| C(["3 · Job close"])
    C -->|Exception details| R["Plant manager"]
    R -->|Decision evidence| C
    C -->|"actual issues, output, conversion cost, scrap"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · First-pass yield"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify production baseline
    Checked --> Proposed: Review material netting
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept job close
    Confirmed --> Reconciled: Verify first-pass yield
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
