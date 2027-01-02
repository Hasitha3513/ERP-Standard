# I09 · Professional services process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Client engagements))
    Engagement terms
      client
      period
      included hours
      rate
    Time approval
      consultant
      task
      approved hours
      date
    Fee statement
      retainer used
      extras
      disbursements
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Consultant"] --> P(["Confirm retainer and rollover policy"])
    U --> T(["Separate internal time from chargeable hours"])
    R["Engagement partner"] --> X(["Review disputed evidence"])
    R --> C(["Verify fee statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Engagement terms"]) --> A["Confirm retainer and rollover policy"]
    A --> B["Separate internal time from chargeable hours"]
    B --> C["Issue itemized incremental fees"]
    C --> G{"Are billable hours approved and unused?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Engagement partner"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Consultant
    participant S as Engagement terms
    participant V as Time approval
    participant F as Fee statement
    actor R as Engagement partner
    U->>S: Confirm retainer and rollover policy
    S->>V: Validated engagement terms reference
    V->>V: Separate internal time from chargeable hours
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate fee statement proposal
    alt Are billable hours approved and unused
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Consultant"] -->|"client, period, included hours, rate"| A(["1 · Engagement terms"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Time approval"])
    U -->|"consultant, task, approved hours, date"| B
    B -->|Evaluated evidence| C(["3 · Fee statement"])
    C -->|Exception details| R["Engagement partner"]
    R -->|Decision evidence| C
    C -->|"retainer used, extras, disbursements"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Billable utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify engagement terms
    Checked --> Proposed: Review time approval
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept fee statement
    Confirmed --> Reconciled: Verify billable utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
