# I58 · Dairy process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Collection centre accounting))
    Producer intake
      producer
      route
      collection ticket
      litres
    Acceptance evidence
      ticket
      approved litres
      rejected litres
      grade
    Producer statement
      grade
      rate version
      deduction
      amount
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Collection clerk"] --> P(["Identify each verified delivery"])
    U --> T(["Apply authorized external inspection results"])
    R["Settlement manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify producer statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Producer intake"]) --> A["Identify each verified delivery"]
    A --> B["Apply authorized external inspection results"]
    B --> C["Price accepted volume by grade"]
    C --> G{"Does every paid litre have an accepted ticket?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Settlement manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Collection clerk
    participant S as Producer intake
    participant V as Acceptance evidence
    participant F as Producer statement
    actor R as Settlement manager
    U->>S: Identify each verified delivery
    S->>V: Validated producer intake reference
    V->>V: Apply authorized external inspection results
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate producer statement proposal
    alt Does every paid litre have an accepted ticket
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Collection clerk"] -->|"producer, route, collection ticket, litres"| A(["1 · Producer intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Acceptance evidence"])
    U -->|"ticket, approved litres, rejected litres, grade"| B
    B -->|Evaluated evidence| C(["3 · Producer statement"])
    C -->|Exception details| R["Settlement manager"]
    R -->|Decision evidence| C
    C -->|"grade, rate version, deduction, amount"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Collection acceptance"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify producer intake
    Checked --> Proposed: Review acceptance evidence
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept producer statement
    Confirmed --> Reconciled: Verify collection acceptance
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
