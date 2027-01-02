# I37 · Travel process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Tour packages))
    Itinerary
      departure
      party size
      service dates
      currency
    Supplier allotment
      hotel rooms
      transport seats
      release date
      reference
    Departure costing
      vendor charges
      confirmed guests
      shared cost
      credits
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Travel consultant"] --> P(["Build the dated package"])
    U --> T(["Check every component before confirmation"])
    R["Tour manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify departure costing"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Itinerary"]) --> A["Build the dated package"]
    A --> B["Check every component before confirmation"]
    B --> C["Calculate final package contribution"]
    C --> G{"Can all travellers be accommodated?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Tour manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Travel consultant
    participant S as Itinerary
    participant V as Supplier allotment
    participant F as Departure costing
    actor R as Tour manager
    U->>S: Build the dated package
    S->>V: Validated itinerary reference
    V->>V: Check every component before confirmation
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate departure costing proposal
    alt Can all travellers be accommodated
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Travel consultant"] -->|"departure, party size, service dates, currency"| A(["1 · Itinerary"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Supplier allotment"])
    U -->|"hotel rooms, transport seats, release date, reference"| B
    B -->|Evaluated evidence| C(["3 · Departure costing"])
    C -->|Exception details| R["Tour manager"]
    R -->|Decision evidence| C
    C -->|"vendor charges, confirmed guests, shared cost, credits"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Departure contribution"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify itinerary
    Checked --> Proposed: Review supplier allotment
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept departure costing
    Confirmed --> Reconciled: Verify departure contribution
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
