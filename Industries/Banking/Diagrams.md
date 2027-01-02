# I19 · Banking process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Branch settlement administration))
    Batch intake
      branch
      external batch
      value date
      currency
    Clearing comparison
      reference
      signed amount
      settlement date
      status
    Suspense resolution
      difference
      owner
      evidence
      disposition
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Branch reconciler"] --> P(["Import authorized core-system summaries"])
    U --> T(["Match distinct clearing references"])
    R["Independent controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify suspense resolution"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Batch intake"]) --> A["Import authorized core-system summaries"]
    A --> B["Match distinct clearing references"]
    B --> C["Route unmatched items to independent review"]
    C --> G{"Do core and settlement totals agree by batch?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Independent controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Branch reconciler
    participant S as Batch intake
    participant V as Clearing comparison
    participant F as Suspense resolution
    actor R as Independent controller
    U->>S: Import authorized core-system summaries
    S->>V: Validated batch intake reference
    V->>V: Match distinct clearing references
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate suspense resolution proposal
    alt Do core and settlement totals agree by batch
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Branch reconciler"] -->|"branch, external batch, value date, currency"| A(["1 · Batch intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Clearing comparison"])
    U -->|"reference, signed amount, settlement date, status"| B
    B -->|Evaluated evidence| C(["3 · Suspense resolution"])
    C -->|Exception details| R["Independent controller"]
    R -->|Decision evidence| C
    C -->|"difference, owner, evidence, disposition"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Batch match rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify batch intake
    Checked --> Proposed: Review clearing comparison
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept suspense resolution
    Confirmed --> Reconciled: Verify batch match rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
