# I23 · Government process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Public expenditure))
    Appropriation
      fund
      programme
      fiscal period
      authorized limit
    Commitment control
      request
      supplier award
      reserved amount
      expiry
    Expenditure return
      actual
      outstanding commitment
      release
      purpose
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Department requester"] --> P(["Identify the permitted funding line"])
    U --> T(["Encumber approved orders"])
    R["Appropriation controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify expenditure return"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Appropriation"]) --> A["Identify the permitted funding line"]
    A --> B["Encumber approved orders"]
    B --> C["Reconcile programme expenditure"]
    C --> G{"Is funding authorized for this purpose and period?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Appropriation controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Department requester
    participant S as Appropriation
    participant V as Commitment control
    participant F as Expenditure return
    actor R as Appropriation controller
    U->>S: Identify the permitted funding line
    S->>V: Validated appropriation reference
    V->>V: Encumber approved orders
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate expenditure return proposal
    alt Is funding authorized for this purpose and period
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Department requester"] -->|"fund, programme, fiscal period, authorized limit"| A(["1 · Appropriation"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Commitment control"])
    U -->|"request, supplier award, reserved amount, expiry"| B
    B -->|Evaluated evidence| C(["3 · Expenditure return"])
    C -->|Exception details| R["Appropriation controller"]
    R -->|Decision evidence| C
    C -->|"actual, outstanding commitment, release, purpose"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Budget utilization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify appropriation
    Checked --> Proposed: Review commitment control
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept expenditure return
    Confirmed --> Reconciled: Verify budget utilization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
