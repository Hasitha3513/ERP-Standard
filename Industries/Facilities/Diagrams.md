# I52 · Facilities process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Building services))
    Space register
      building
      floor
      area
      occupation dates
    Maintenance requests
      asset
      tenant reference
      fault
      completion
    Service allocation
      period
      eligible cost
      area days
      charge
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Facilities coordinator"] --> P(["Identify chargeable occupied spaces"])
    U --> T(["Separate recoverable work from landlord responsibility"])
    R["Property manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify service allocation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Space register"]) --> A["Identify chargeable occupied spaces"]
    A --> B["Separate recoverable work from landlord responsibility"]
    B --> C["Apportion common costs under approved terms"]
    C --> G{"Are occupied area and recoverable costs evidenced?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Property manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Facilities coordinator
    participant S as Space register
    participant V as Maintenance requests
    participant F as Service allocation
    actor R as Property manager
    U->>S: Identify chargeable occupied spaces
    S->>V: Validated space register reference
    V->>V: Separate recoverable work from landlord responsibility
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate service allocation proposal
    alt Are occupied area and recoverable costs evidenced
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Facilities coordinator"] -->|"building, floor, area, occupation dates"| A(["1 · Space register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Maintenance requests"])
    U -->|"asset, tenant reference, fault, completion"| B
    B -->|Evaluated evidence| C(["3 · Service allocation"])
    C -->|Exception details| R["Property manager"]
    R -->|Decision evidence| C
    C -->|"period, eligible cost, area days, charge"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Recoverable cost coverage"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify space register
    Checked --> Proposed: Review maintenance requests
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept service allocation
    Confirmed --> Reconciled: Verify recoverable cost coverage
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
