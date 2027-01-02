# I29 · Maritime process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Container turnaround))
    Container custody
      container
      terminal
      gate time
      condition
    Free time
      agreement
      start date
      included days
      calendar
    Delay billing
      charge days
      band
      rate
      accepted exceptions
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Shipping coordinator"] --> P(["Track gate-out and gate-in events"])
    U --> T(["Select the applicable agreed counting rule"])
    R["Freight controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify delay billing"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Container custody"]) --> A["Track gate-out and gate-in events"]
    A --> B["Select the applicable agreed counting rule"]
    B --> C["Reconcile carrier charge to custody events"]
    C --> G{"Is the return interval verified?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Freight controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Shipping coordinator
    participant S as Container custody
    participant V as Free time
    participant F as Delay billing
    actor R as Freight controller
    U->>S: Track gate-out and gate-in events
    S->>V: Validated container custody reference
    V->>V: Select the applicable agreed counting rule
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate delay billing proposal
    alt Is the return interval verified
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Shipping coordinator"] -->|"container, terminal, gate time, condition"| A(["1 · Container custody"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Free time"])
    U -->|"agreement, start date, included days, calendar"| B
    B -->|Evaluated evidence| C(["3 · Delay billing"])
    C -->|Exception details| R["Freight controller"]
    R -->|Decision evidence| C
    C -->|"charge days, band, rate, accepted exceptions"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Average container dwell"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify container custody
    Checked --> Proposed: Review free time
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept delay billing
    Confirmed --> Reconciled: Verify average container dwell
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
