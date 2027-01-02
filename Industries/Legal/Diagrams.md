# I39 · Law firms process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Matter administration))
    Matter acceptance
      client token
      matter
      conflict decision
      access group
    Time recording
      matter
      professional
      duration
      charge category
    Fee review
      approved units
      agreed rate
      expenses
      reductions
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Matter coordinator"] --> P(["Record an authorized conflict review"])
    U --> T(["Approve billable effort under engagement terms"])
    R["Responsible partner"] --> X(["Review disputed evidence"])
    R --> C(["Verify fee review"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Matter acceptance"]) --> A["Record an authorized conflict review"]
    A --> B["Approve billable effort under engagement terms"]
    B --> C["Prepare reviewed client statement"]
    C --> G{"Are matter access and charges approved?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Responsible partner"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Matter coordinator
    participant S as Matter acceptance
    participant V as Time recording
    participant F as Fee review
    actor R as Responsible partner
    U->>S: Record an authorized conflict review
    S->>V: Validated matter acceptance reference
    V->>V: Approve billable effort under engagement terms
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate fee review proposal
    alt Are matter access and charges approved
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Matter coordinator"] -->|"client token, matter, conflict decision, access group"| A(["1 · Matter acceptance"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Time recording"])
    U -->|"matter, professional, duration, charge category"| B
    B -->|Evaluated evidence| C(["3 · Fee review"])
    C -->|Exception details| R["Responsible partner"]
    R -->|Decision evidence| C
    C -->|"approved units, agreed rate, expenses, reductions"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Fee realization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify matter acceptance
    Checked --> Proposed: Review time recording
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept fee review
    Confirmed --> Reconciled: Verify fee realization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
