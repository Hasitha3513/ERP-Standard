# I40 · Franchise process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Franchise settlement))
    Agreement terms
      outlet
      brand
      territory
      rate version
    Sales declaration
      outlet period
      accepted sales
      exclusions
      returns
    Royalty statement
      eligible base
      rate
      credit
      settlement
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Outlet accountant"] --> P(["Confirm agreement effective at sale time"])
    U --> T(["Match summarized outlet totals"])
    R["Franchise controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify royalty statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Agreement terms"]) --> A["Confirm agreement effective at sale time"]
    A --> B["Match summarized outlet totals"]
    B --> C["Calculate agreed royalty and issue statement"]
    C --> G{"Is the declared base reconciled to agreed sales?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Franchise controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Outlet accountant
    participant S as Agreement terms
    participant V as Sales declaration
    participant F as Royalty statement
    actor R as Franchise controller
    U->>S: Confirm agreement effective at sale time
    S->>V: Validated agreement terms reference
    V->>V: Match summarized outlet totals
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate royalty statement proposal
    alt Is the declared base reconciled to agreed sales
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Outlet accountant"] -->|"outlet, brand, territory, rate version"| A(["1 · Agreement terms"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Sales declaration"])
    U -->|"outlet period, accepted sales, exclusions, returns"| B
    B -->|Evaluated evidence| C(["3 · Royalty statement"])
    C -->|Exception details| R["Franchise controller"]
    R -->|Decision evidence| C
    C -->|"eligible base, rate, credit, settlement"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Declaration completeness"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify agreement terms
    Checked --> Proposed: Review sales declaration
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept royalty statement
    Confirmed --> Reconciled: Verify declaration completeness
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
