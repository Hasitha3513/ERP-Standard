# I04 · Apparel process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Style production))
    Buyer matrix
      style
      colour
      size
      ordered units
    Cut bundles
      roll
      shade
      cut count
      bundle
    Ratio packing
      carton
      size
      passed units
      label
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Merchandiser"] --> P(["Freeze the accepted size breakdown"])
    U --> T(["Trace fabric into sewing bundles"])
    R["Production manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify ratio packing"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Buyer matrix"]) --> A["Freeze the accepted size breakdown"]
    A --> B["Trace fabric into sewing bundles"]
    B --> C["Build buyer-specific assortment"]
    C --> G{"Can each carton meet the exact ratio?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Production manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Merchandiser
    participant S as Buyer matrix
    participant V as Cut bundles
    participant F as Ratio packing
    actor R as Production manager
    U->>S: Freeze the accepted size breakdown
    S->>V: Validated buyer matrix reference
    V->>V: Trace fabric into sewing bundles
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate ratio packing proposal
    alt Can each carton meet the exact ratio
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Merchandiser"] -->|"style, colour, size, ordered units"| A(["1 · Buyer matrix"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Cut bundles"])
    U -->|"roll, shade, cut count, bundle"| B
    B -->|Evaluated evidence| C(["3 · Ratio packing"])
    C -->|Exception details| R["Production manager"]
    R -->|Decision evidence| C
    C -->|"carton, size, passed units, label"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Fabric utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify buyer matrix
    Checked --> Proposed: Review cut bundles
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept ratio packing
    Confirmed --> Reconciled: Verify fabric utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
