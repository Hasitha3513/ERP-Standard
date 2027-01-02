# I60 · BPO and contact centres process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Client service delivery))
    Client queues
      client
      queue
      work type
      service target
    Effort review
      case
      approved minutes
      nonbillable time
      disposition
    Service statement
      accepted cases
      timely cases
      excluded cases
      charges
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Team leader"] --> P(["Define eligible work and response window"])
    U --> T(["Validate accepted effort against timesheets"])
    R["Account manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify service statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Client queues"]) --> A["Define eligible work and response window"]
    A --> B["Validate accepted effort against timesheets"]
    B --> C["Calculate service attainment and fee evidence"]
    C --> G{"Is the eligible case cohort reconciled?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Account manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Team leader
    participant S as Client queues
    participant V as Effort review
    participant F as Service statement
    actor R as Account manager
    U->>S: Define eligible work and response window
    S->>V: Validated client queues reference
    V->>V: Validate accepted effort against timesheets
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate service statement proposal
    alt Is the eligible case cohort reconciled
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Team leader"] -->|"client, queue, work type, service target"| A(["1 · Client queues"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Effort review"])
    U -->|"case, approved minutes, nonbillable time, disposition"| B
    B -->|Evaluated evidence| C(["3 · Service statement"])
    C -->|Exception details| R["Account manager"]
    R -->|Decision evidence| C
    C -->|"accepted cases, timely cases, excluded cases, charges"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Chargeable utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify client queues
    Checked --> Proposed: Review effort review
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept service statement
    Confirmed --> Reconciled: Verify chargeable utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
