# I33 · Printing and packaging process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Print production))
    Artwork control
      job
      proof version
      trim size
      client signoff
    Sheet planning
      finished units
      impressions per sheet
      setup sheets
      stock
    Finishing count
      passed units
      rejects
      overrun
      delivery
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Estimator"] --> P(["Approve exact artwork before scheduling"])
    U --> T(["Estimate whole sheets needed"])
    R["Production lead"] --> X(["Review disputed evidence"])
    R --> C(["Verify finishing count"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Artwork control"]) --> A["Approve exact artwork before scheduling"]
    A --> B["Estimate whole sheets needed"]
    B --> C["Match accepted output to order tolerance"]
    C --> G{"Are layout and output within approved limits?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Production lead"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Estimator
    participant S as Artwork control
    participant V as Sheet planning
    participant F as Finishing count
    actor R as Production lead
    U->>S: Approve exact artwork before scheduling
    S->>V: Validated artwork control reference
    V->>V: Estimate whole sheets needed
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate finishing count proposal
    alt Are layout and output within approved limits
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Estimator"] -->|"job, proof version, trim size, client signoff"| A(["1 · Artwork control"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Sheet planning"])
    U -->|"finished units, impressions per sheet, setup sheets, stock"| B
    B -->|Evaluated evidence| C(["3 · Finishing count"])
    C -->|Exception details| R["Production lead"]
    R -->|Decision evidence| C
    C -->|"passed units, rejects, overrun, delivery"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Spoilage rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify artwork control
    Checked --> Proposed: Review sheet planning
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept finishing count
    Confirmed --> Reconciled: Verify spoilage rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
