# I57 · Media and advertising process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Advertising inventory))
    Placement contract
      campaign
      channel
      booked units
      period
    Delivery evidence
      placement
      verified units
      invalid units
      cutoff
    Makegood review
      contracted units
      eligible delivery
      replacement
      credit
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Campaign coordinator"] --> P(["Freeze agreed placement terms"])
    U --> T(["Match independently confirmed delivery"])
    R["Commercial manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify makegood review"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Placement contract"]) --> A["Freeze agreed placement terms"]
    A --> B["Match independently confirmed delivery"]
    B --> C["Assign approved replacement inventory"]
    C --> G{"Has eligible delivery met the contracted amount?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Commercial manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Campaign coordinator
    participant S as Placement contract
    participant V as Delivery evidence
    participant F as Makegood review
    actor R as Commercial manager
    U->>S: Freeze agreed placement terms
    S->>V: Validated placement contract reference
    V->>V: Match independently confirmed delivery
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate makegood review proposal
    alt Has eligible delivery met the contracted amount
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Campaign coordinator"] -->|"campaign, channel, booked units, period"| A(["1 · Placement contract"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Delivery evidence"])
    U -->|"placement, verified units, invalid units, cutoff"| B
    B -->|Evaluated evidence| C(["3 · Makegood review"])
    C -->|Exception details| R["Commercial manager"]
    R -->|Decision evidence| C
    C -->|"contracted units, eligible delivery, replacement, credit"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Delivery attainment"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify placement contract
    Checked --> Proposed: Review delivery evidence
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept makegood review
    Confirmed --> Reconciled: Verify delivery attainment
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
