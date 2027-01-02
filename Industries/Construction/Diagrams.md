# I06 · Construction process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Contract certification))
    Site baseline
      BOQ
      quantity
      agreed rate
      site
    Progress measurement
      period
      cumulative work
      signed change
    Retention release
      certificate
      retention
      release evidence
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Quantity surveyor"] --> P(["Freeze accepted work quantities"])
    U --> T(["Compare measured work with authorized ceiling"])
    R["Contract manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify retention release"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Site baseline"]) --> A["Freeze accepted work quantities"]
    A --> B["Compare measured work with authorized ceiling"]
    B --> C["Issue incremental certificate and track holdback"]
    C --> G{"Is cumulative work within the revised ceiling?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Contract manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Quantity surveyor
    participant S as Site baseline
    participant V as Progress measurement
    participant F as Retention release
    actor R as Contract manager
    U->>S: Freeze accepted work quantities
    S->>V: Validated site baseline reference
    V->>V: Compare measured work with authorized ceiling
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate retention release proposal
    alt Is cumulative work within the revised ceiling
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Quantity surveyor"] -->|"BOQ, quantity, agreed rate, site"| A(["1 · Site baseline"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Progress measurement"])
    U -->|"period, cumulative work, signed change"| B
    B -->|Evaluated evidence| C(["3 · Retention release"])
    C -->|Exception details| R["Contract manager"]
    R -->|Decision evidence| C
    C -->|"certificate, retention, release evidence"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Remaining retention"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify site baseline
    Checked --> Proposed: Review progress measurement
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept retention release
    Confirmed --> Reconciled: Verify remaining retention
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
