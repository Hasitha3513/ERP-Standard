# I54 · Wholesale process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Bulk order pricing))
    Trade terms
      customer group
      pack factor
      quantity break
      expiry
    Credit reservation
      open debt
      active holds
      proposed value
      ceiling
    Bulk fulfilment
      ordered units
      accepted units
      backorder
      billable
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Account executive"] --> P(["Select active wholesale terms"])
    U --> T(["Reserve exposure for confirmed orders"])
    R["Credit manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify bulk fulfilment"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Trade terms"]) --> A["Select active wholesale terms"]
    A --> B["Reserve exposure for confirmed orders"]
    B --> C["Invoice accepted quantities at agreed rates"]
    C --> G{"Does exposure remain within the customer limit?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Credit manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Account executive
    participant S as Trade terms
    participant V as Credit reservation
    participant F as Bulk fulfilment
    actor R as Credit manager
    U->>S: Select active wholesale terms
    S->>V: Validated trade terms reference
    V->>V: Reserve exposure for confirmed orders
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate bulk fulfilment proposal
    alt Does exposure remain within the customer limit
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Account executive"] -->|"customer group, pack factor, quantity break, expiry"| A(["1 · Trade terms"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Credit reservation"])
    U -->|"open debt, active holds, proposed value, ceiling"| B
    B -->|Evaluated evidence| C(["3 · Bulk fulfilment"])
    C -->|Exception details| R["Credit manager"]
    R -->|Decision evidence| C
    C -->|"ordered units, accepted units, backorder, billable"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Unit fill rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify trade terms
    Checked --> Proposed: Review credit reservation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept bulk fulfilment
    Confirmed --> Reconciled: Verify unit fill rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
