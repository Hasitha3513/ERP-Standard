# I38 · Events process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Ticketed events))
    Seat plan
      venue
      zone
      event
      sellable capacity
    Ticket hold
      seat reference
      cart
      expiry
      payment
    Entry reconciliation
      ticket
      admission time
      cancellation
      reentry
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Box office agent"] --> P(["Freeze the approved commercial seat plan"])
    U --> T(["Convert valid holds to issued tickets"])
    R["Event controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify entry reconciliation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Seat plan"]) --> A["Freeze the approved commercial seat plan"]
    A --> B["Convert valid holds to issued tickets"]
    B --> C["Count distinct admitted tickets"]
    C --> G{"Are valid tickets within sellable capacity?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Event controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Box office agent
    participant S as Seat plan
    participant V as Ticket hold
    participant F as Entry reconciliation
    actor R as Event controller
    U->>S: Freeze the approved commercial seat plan
    S->>V: Validated seat plan reference
    V->>V: Convert valid holds to issued tickets
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate entry reconciliation proposal
    alt Are valid tickets within sellable capacity
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Box office agent"] -->|"venue, zone, event, sellable capacity"| A(["1 · Seat plan"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Ticket hold"])
    U -->|"seat reference, cart, expiry, payment"| B
    B -->|Evaluated evidence| C(["3 · Entry reconciliation"])
    C -->|Exception details| R["Event controller"]
    R -->|Decision evidence| C
    C -->|"ticket, admission time, cancellation, reentry"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Attendance conversion"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify seat plan
    Checked --> Proposed: Review ticket hold
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept entry reconciliation
    Confirmed --> Reconciled: Verify attendance conversion
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
