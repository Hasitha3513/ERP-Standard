# I51 · Subscription Services process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Recurring service plans))
    Service periods
      agreement
      rate
      start
      end
    Pause accounting
      service window
      suspension
      restart
      reason
    Charge run
      interval
      eligible days
      excess units
      invoice
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Contract officer"] --> P(["Freeze effective plan terms"])
    U --> T(["Combine overlapping eligible pauses"])
    R["Billing manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify charge run"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Service periods"]) --> A["Freeze effective plan terms"]
    A --> B["Combine overlapping eligible pauses"]
    B --> C["Apply agreed proration and usage"]
    C --> G{"Is each billable interval unique and supported?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Billing manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Contract officer
    participant S as Service periods
    participant V as Pause accounting
    participant F as Charge run
    actor R as Billing manager
    U->>S: Freeze effective plan terms
    S->>V: Validated service periods reference
    V->>V: Combine overlapping eligible pauses
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate charge run proposal
    alt Is each billable interval unique and supported
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Contract officer"] -->|"agreement, rate, start, end"| A(["1 · Service periods"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Pause accounting"])
    U -->|"service window, suspension, restart, reason"| B
    B -->|Evaluated evidence| C(["3 · Charge run"])
    C -->|Exception details| R["Billing manager"]
    R -->|Decision evidence| C
    C -->|"interval, eligible days, excess units, invoice"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Renewal rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify service periods
    Checked --> Proposed: Review pause accounting
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept charge run
    Confirmed --> Reconciled: Verify renewal rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
