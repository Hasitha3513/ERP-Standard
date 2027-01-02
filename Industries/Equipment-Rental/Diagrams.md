# I50 · Equipment Rental process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Plant hire))
    Hire window
      asset
      checkout
      expected return
      buffer
    Meter handover
      dispatch
      initial reading
      final reading
      included hours
    Deposit settlement
      deposit
      usage fee
      approved damage
      refund
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Rental agent"] --> P(["Reserve an eligible serial"])
    U --> T(["Confirm actual usage and condition"])
    R["Fleet supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify deposit settlement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Hire window"]) --> A["Reserve an eligible serial"]
    A --> B["Confirm actual usage and condition"]
    B --> C["Offset only authorized charges"]
    C --> G{"Are meter evidence and charge approvals complete?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Fleet supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Rental agent
    participant S as Hire window
    participant V as Meter handover
    participant F as Deposit settlement
    actor R as Fleet supervisor
    U->>S: Reserve an eligible serial
    S->>V: Validated hire window reference
    V->>V: Confirm actual usage and condition
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate deposit settlement proposal
    alt Are meter evidence and charge approvals complete
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Rental agent"] -->|"asset, checkout, expected return, buffer"| A(["1 · Hire window"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Meter handover"])
    U -->|"dispatch, initial reading, final reading, included hours"| B
    B -->|Evaluated evidence| C(["3 · Deposit settlement"])
    C -->|Exception details| R["Fleet supervisor"]
    R -->|Decision evidence| C
    C -->|"deposit, usage fee, approved damage, refund"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Hire utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify hire window
    Checked --> Proposed: Review meter handover
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept deposit settlement
    Confirmed --> Reconciled: Verify hire utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
