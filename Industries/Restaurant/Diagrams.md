# I15 · Restaurant process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Kitchen and table service))
    Table order
      table
      seat
      menu revision
      modifier
    Kitchen dispatch
      ticket line
      station
      sent units
      voids
    Split check
      seat
      shared item
      share
      tender
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Server"] --> P(["Open a ticket and confirm item modifiers"])
    U --> T(["Route only changed quantities to kitchen"])
    R["Shift lead"] --> X(["Review disputed evidence"])
    R --> C(["Verify split check"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Table order"]) --> A["Open a ticket and confirm item modifiers"]
    A --> B["Route only changed quantities to kitchen"]
    B --> C["Allocate shared items and close each seat"]
    C --> G{"Do seat totals equal the final check?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Shift lead"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Server
    participant S as Table order
    participant V as Kitchen dispatch
    participant F as Split check
    actor R as Shift lead
    U->>S: Open a ticket and confirm item modifiers
    S->>V: Validated table order reference
    V->>V: Route only changed quantities to kitchen
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate split check proposal
    alt Do seat totals equal the final check
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Server"] -->|"table, seat, menu revision, modifier"| A(["1 · Table order"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Kitchen dispatch"])
    U -->|"ticket line, station, sent units, voids"| B
    B -->|Evaluated evidence| C(["3 · Split check"])
    C -->|Exception details| R["Shift lead"]
    R -->|Decision evidence| C
    C -->|"seat, shared item, share, tender"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Kitchen waste rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify table order
    Checked --> Proposed: Review kitchen dispatch
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept split check
    Confirmed --> Reconciled: Verify kitchen waste rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
