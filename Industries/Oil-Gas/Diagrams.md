# I31 · Oil and gas process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Bulk fuel custody))
    Storage register
      tank reference
      product
      owner
      agreed unit
    Movement documents
      transfer reference
      accepted receipt
      issue
      cutoff
    Period balance
      opening
      movements
      closing
      approved adjustments
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Terminal clerk"] --> P(["Identify authorized custody balances"])
    U --> T(["Record externally verified commercial movements"])
    R["Inventory controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify period balance"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Storage register"]) --> A["Identify authorized custody balances"]
    A --> B["Record externally verified commercial movements"]
    B --> C["Compare recorded and independently measured balances"]
    C --> G{"Are all quantities comparable and supported?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Inventory controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Terminal clerk
    participant S as Storage register
    participant V as Movement documents
    participant F as Period balance
    actor R as Inventory controller
    U->>S: Identify authorized custody balances
    S->>V: Validated storage register reference
    V->>V: Record externally verified commercial movements
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate period balance proposal
    alt Are all quantities comparable and supported
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Terminal clerk"] -->|"tank reference, product, owner, agreed unit"| A(["1 · Storage register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Movement documents"])
    U -->|"transfer reference, accepted receipt, issue, cutoff"| B
    B -->|Evaluated evidence| C(["3 · Period balance"])
    C -->|Exception details| R["Inventory controller"]
    R -->|Decision evidence| C
    C -->|"opening, movements, closing, approved adjustments"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Book-to-measurement gap"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify storage register
    Checked --> Proposed: Review movement documents
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept period balance
    Confirmed --> Reconciled: Verify book-to-measurement gap
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
