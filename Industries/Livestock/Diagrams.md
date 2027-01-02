# I46 · Livestock process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Herd register))
    Animal register
      tag
      group
      owner
      arrival date
    Group movement
      tag
      origin
      destination
      event date
    Herd census
      opening
      additions
      exits
      counted
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Farm recorder"] --> P(["Verify individual identification"])
    U --> T(["Transfer custody with paired evidence"])
    R["Herd manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify herd census"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Animal register"]) --> A["Verify individual identification"]
    A --> B["Transfer custody with paired evidence"]
    B --> C["Reconcile individual and group totals"]
    C --> G{"Does verified headcount balance?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Herd manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Farm recorder
    participant S as Animal register
    participant V as Group movement
    participant F as Herd census
    actor R as Herd manager
    U->>S: Verify individual identification
    S->>V: Validated animal register reference
    V->>V: Transfer custody with paired evidence
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate herd census proposal
    alt Does verified headcount balance
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Farm recorder"] -->|"tag, group, owner, arrival date"| A(["1 · Animal register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Group movement"])
    U -->|"tag, origin, destination, event date"| B
    B -->|Evaluated evidence| C(["3 · Herd census"])
    C -->|Exception details| R["Herd manager"]
    R -->|Decision evidence| C
    C -->|"opening, additions, exits, counted"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Census coverage"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify animal register
    Checked --> Proposed: Review group movement
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept herd census
    Confirmed --> Reconciled: Verify census coverage
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
