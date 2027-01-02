# I02 · Distribution process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Van sales))
    Route allocation
      van
      SKU
      load
      route
    Shop visit
      stop
      signed units
      receipt
      credit
    Depot return
      unsold
      damaged
      carried
      cash handed
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Route seller"] --> P(["Move verified load into van custody"])
    U --> T(["Record delivered quantities and collections"])
    R["Depot supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify depot return"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Route allocation"]) --> A["Move verified load into van custody"]
    A --> B["Record delivered quantities and collections"]
    B --> C["Count residual goods and hand over funds"]
    C --> G{"Do van stock and cash both reconcile?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Depot supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Route seller
    participant S as Route allocation
    participant V as Shop visit
    participant F as Depot return
    actor R as Depot supervisor
    U->>S: Move verified load into van custody
    S->>V: Validated route allocation reference
    V->>V: Record delivered quantities and collections
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate depot return proposal
    alt Do van stock and cash both reconcile
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Route seller"] -->|"van, SKU, load, route"| A(["1 · Route allocation"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Shop visit"])
    U -->|"stop, signed units, receipt, credit"| B
    B -->|Evaluated evidence| C(["3 · Depot return"])
    C -->|Exception details| R["Depot supervisor"]
    R -->|Decision evidence| C
    C -->|"unsold, damaged, carried, cash handed"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Route collection rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify route allocation
    Checked --> Proposed: Review shop visit
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept depot return
    Confirmed --> Reconciled: Verify route collection rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
