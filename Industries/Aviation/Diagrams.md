# I28 · Airlines and aviation process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Passenger booking administration))
    Segment inventory
      flight reference
      date
      cabin
      approved seats
    Booking hold
      passenger token
      segment
      party size
      expiry
    Ticket exchange
      original ticket
      new segment
      credit
      fare difference
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Reservations agent"] --> P(["Load commercial capacity from authorized operations"])
    U --> T(["Reserve seats for all requested segments"])
    R["Commercial supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify ticket exchange"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Segment inventory"]) --> A["Load commercial capacity from authorized operations"]
    A --> B["Reserve seats for all requested segments"]
    B --> C["Reconcile replacement ticket evidence"]
    C --> G{"Is sufficient capacity available on every segment?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Commercial supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Reservations agent
    participant S as Segment inventory
    participant V as Booking hold
    participant F as Ticket exchange
    actor R as Commercial supervisor
    U->>S: Load commercial capacity from authorized operations
    S->>V: Validated segment inventory reference
    V->>V: Reserve seats for all requested segments
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate ticket exchange proposal
    alt Is sufficient capacity available on every segment
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Reservations agent"] -->|"flight reference, date, cabin, approved seats"| A(["1 · Segment inventory"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Booking hold"])
    U -->|"passenger token, segment, party size, expiry"| B
    B -->|Evaluated evidence| C(["3 · Ticket exchange"])
    C -->|Exception details| R["Commercial supervisor"]
    R -->|Decision evidence| C
    C -->|"original ticket, new segment, credit, fare difference"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Commercial seat utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify segment inventory
    Checked --> Proposed: Review booking hold
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept ticket exchange
    Confirmed --> Reconciled: Verify commercial seat utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
