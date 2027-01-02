# I35 · Jewellery process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Precious material custody))
    Metal intake
      lot
      declared grade
      gross weight
      owner
    Artisan issue
      job
      issued weight
      stone weight
      return reference
    Weight reconciliation
      finished metal
      recoverable scrap
      residual
      approval
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Workshop issuer"] --> P(["Separate owned and customer materials"])
    U --> T(["Record signed custody by job"])
    R["Independent custodian"] --> X(["Review disputed evidence"])
    R --> C(["Verify weight reconciliation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Metal intake"]) --> A["Separate owned and customer materials"]
    A --> B["Record signed custody by job"]
    B --> C["Reconcile same-grade material before job closure"]
    C --> G{"Is all issued metal accounted for?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Independent custodian"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Workshop issuer
    participant S as Metal intake
    participant V as Artisan issue
    participant F as Weight reconciliation
    actor R as Independent custodian
    U->>S: Separate owned and customer materials
    S->>V: Validated metal intake reference
    V->>V: Record signed custody by job
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate weight reconciliation proposal
    alt Is all issued metal accounted for
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Workshop issuer"] -->|"lot, declared grade, gross weight, owner"| A(["1 · Metal intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Artisan issue"])
    U -->|"job, issued weight, stone weight, return reference"| B
    B -->|Evaluated evidence| C(["3 · Weight reconciliation"])
    C -->|Exception details| R["Independent custodian"]
    R -->|Decision evidence| C
    C -->|"finished metal, recoverable scrap, residual, approval"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Custody variance rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify metal intake
    Checked --> Proposed: Review artisan issue
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept weight reconciliation
    Confirmed --> Reconciled: Verify custody variance rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
