# I21 · Microfinance process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Field collections))
    Repayment schedule
      agreement
      instalment
      due date
      approved amount
    Field receipt
      device ID
      instalment
      amount
      receipt time
    Cash handover
      collector
      verified deposit
      reversal
      difference
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Collection officer"] --> P(["Load a reviewed payment schedule"])
    U --> T(["Record customer acknowledgement"])
    R["Branch supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify cash handover"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Repayment schedule"]) --> A["Load a reviewed payment schedule"]
    A --> B["Record customer acknowledgement"]
    B --> C["Match receipt totals to cash handed over"]
    C --> G{"Do field receipts match verified handover?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Branch supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Collection officer
    participant S as Repayment schedule
    participant V as Field receipt
    participant F as Cash handover
    actor R as Branch supervisor
    U->>S: Load a reviewed payment schedule
    S->>V: Validated repayment schedule reference
    V->>V: Record customer acknowledgement
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate cash handover proposal
    alt Do field receipts match verified handover
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Collection officer"] -->|"agreement, instalment, due date, approved amount"| A(["1 · Repayment schedule"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Field receipt"])
    U -->|"device ID, instalment, amount, receipt time"| B
    B -->|Evaluated evidence| C(["3 · Cash handover"])
    C -->|Exception details| R["Branch supervisor"]
    R -->|Decision evidence| C
    C -->|"collector, verified deposit, reversal, difference"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Receipt reconciliation rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify repayment schedule
    Checked --> Proposed: Review field receipt
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept cash handover
    Confirmed --> Reconciled: Verify receipt reconciliation rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
