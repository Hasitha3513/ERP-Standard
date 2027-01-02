# I48 · Sports and member clubs process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Membership and facilities))
    Membership plan
      member
      active dates
      entitlement
      freeze
    Court scheduling
      court
      start
      duration
      booking
    Attendance credit
      session
      visit reference
      included visits
      balance
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Club coordinator"] --> P(["Verify active access on booking date"])
    U --> T(["Reserve available facility intervals"])
    R["Club manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify attendance credit"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Membership plan"]) --> A["Verify active access on booking date"]
    A --> B["Reserve available facility intervals"]
    B --> C["Apply confirmed visits to member allowance"]
    C --> G{"Are interval and membership entitlement valid?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Club manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Club coordinator
    participant S as Membership plan
    participant V as Court scheduling
    participant F as Attendance credit
    actor R as Club manager
    U->>S: Verify active access on booking date
    S->>V: Validated membership plan reference
    V->>V: Reserve available facility intervals
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate attendance credit proposal
    alt Are interval and membership entitlement valid
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Club coordinator"] -->|"member, active dates, entitlement, freeze"| A(["1 · Membership plan"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Court scheduling"])
    U -->|"court, start, duration, booking"| B
    B -->|Evaluated evidence| C(["3 · Attendance credit"])
    C -->|Exception details| R["Club manager"]
    R -->|Decision evidence| C
    C -->|"session, visit reference, included visits, balance"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Court utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify membership plan
    Checked --> Proposed: Review court scheduling
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept attendance credit
    Confirmed --> Reconciled: Verify court utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
