# I18 · Real Estate process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Property transactions))
    Unit availability
      project
      unit
      tenure
      blocked dates
    Reservation terms
      buyer
      booking expiry
      deposit
      version
    Instalment ledger
      milestone
      due amount
      receipt
      released unit
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Property officer"] --> P(["Identify units for sale or occupancy"])
    U --> T(["Reserve a unit against agreed evidence"])
    R["Portfolio manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify instalment ledger"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Unit availability"]) --> A["Identify units for sale or occupancy"]
    A --> B["Reserve a unit against agreed evidence"]
    B --> C["Match approved stages and collections"]
    C --> G{"Are due milestones and receipts matched?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Portfolio manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Property officer
    participant S as Unit availability
    participant V as Reservation terms
    participant F as Instalment ledger
    actor R as Portfolio manager
    U->>S: Identify units for sale or occupancy
    S->>V: Validated unit availability reference
    V->>V: Reserve a unit against agreed evidence
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate instalment ledger proposal
    alt Are due milestones and receipts matched
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Property officer"] -->|"project, unit, tenure, blocked dates"| A(["1 · Unit availability"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Reservation terms"])
    U -->|"buyer, booking expiry, deposit, version"| B
    B -->|Evaluated evidence| C(["3 · Instalment ledger"])
    C -->|Exception details| R["Portfolio manager"]
    R -->|Decision evidence| C
    C -->|"milestone, due amount, receipt, released unit"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Committed occupancy"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify unit availability
    Checked --> Proposed: Review reservation terms
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept instalment ledger
    Confirmed --> Reconciled: Verify committed occupancy
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
