# I41 · Cooperative process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Member patronage))
    Member register
      member
      membership dates
      class
      status
    Trading record
      member
      transaction
      eligible value
      return
    Approved allocation
      pool
      eligible weight
      share
      balance
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Member registrar"] --> P(["Verify period eligibility"])
    U --> T(["Summarize qualifying net activity"])
    R["Committee reviewer"] --> X(["Review disputed evidence"])
    R --> C(["Verify approved allocation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Member register"]) --> A["Verify period eligibility"]
    A --> B["Summarize qualifying net activity"]
    B --> C["Allocate only the authorized distribution pool"]
    C --> G{"Do allocations equal the approved pool?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Committee reviewer"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Member registrar
    participant S as Member register
    participant V as Trading record
    participant F as Approved allocation
    actor R as Committee reviewer
    U->>S: Verify period eligibility
    S->>V: Validated member register reference
    V->>V: Summarize qualifying net activity
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate approved allocation proposal
    alt Do allocations equal the approved pool
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Member registrar"] -->|"member, membership dates, class, status"| A(["1 · Member register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Trading record"])
    U -->|"member, transaction, eligible value, return"| B
    B -->|Evaluated evidence| C(["3 · Approved allocation"])
    C -->|Exception details| R["Committee reviewer"]
    R -->|Decision evidence| C
    C -->|"pool, eligible weight, share, balance"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Participation rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify member register
    Checked --> Proposed: Review trading record
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept approved allocation
    Confirmed --> Reconciled: Verify participation rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
