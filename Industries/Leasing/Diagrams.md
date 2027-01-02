# I22 · Leasing process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Lease servicing))
    Asset schedule
      asset tag
      agreement
      dated instalment
      party
    Payment application
      due line
      amount
      receipt
      residual
    End of term
      inspection
      residual decision
      closure evidence
      handover
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Lease officer"] --> P(["Link one approved funded asset to the schedule"])
    U --> T(["Apply receipts in the contract-approved order"])
    R["Finance reviewer"] --> X(["Review disputed evidence"])
    R --> C(["Verify end of term"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Asset schedule"]) --> A["Link one approved funded asset to the schedule"]
    A --> B["Apply receipts in the contract-approved order"]
    B --> C["Track authorized return or ownership transfer"]
    C --> G{"Are all scheduled obligations and custody decisions resolved?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Finance reviewer"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Lease officer
    participant S as Asset schedule
    participant V as Payment application
    participant F as End of term
    actor R as Finance reviewer
    U->>S: Link one approved funded asset to the schedule
    S->>V: Validated asset schedule reference
    V->>V: Apply receipts in the contract-approved order
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate end of term proposal
    alt Are all scheduled obligations and custody decisions resolved
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Lease officer"] -->|"asset tag, agreement, dated instalment, party"| A(["1 · Asset schedule"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Payment application"])
    U -->|"due line, amount, receipt, residual"| B
    B -->|Evaluated evidence| C(["3 · End of term"])
    C -->|Exception details| R["Finance reviewer"]
    R -->|Decision evidence| C
    C -->|"inspection, residual decision, closure evidence, handover"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Instalment arrears ratio"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify asset schedule
    Checked --> Proposed: Review payment application
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept end of term
    Confirmed --> Reconciled: Verify instalment arrears ratio
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
