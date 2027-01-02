# I25 · Telecommunications process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Subscriber usage))
    Plan activation
      subscriber token
      plan revision
      entitlement
      activation time
    Usage mediation
      source event
      timestamp
      units
      service type
    Allowance rating
      bucket
      included units
      overage
      rate
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Service administrator"] --> P(["Confirm the effective service window"])
    U --> T(["Normalize usage into the rated unit"])
    R["Billing controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify allowance rating"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Plan activation"]) --> A["Confirm the effective service window"]
    A --> B["Normalize usage into the rated unit"]
    B --> C["Apply the selected plan to the period"]
    C --> G{"Is every included event unique and eligible?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Billing controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Service administrator
    participant S as Plan activation
    participant V as Usage mediation
    participant F as Allowance rating
    actor R as Billing controller
    U->>S: Confirm the effective service window
    S->>V: Validated plan activation reference
    V->>V: Normalize usage into the rated unit
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate allowance rating proposal
    alt Is every included event unique and eligible
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Service administrator"] -->|"subscriber token, plan revision, entitlement, activation time"| A(["1 · Plan activation"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Usage mediation"])
    U -->|"source event, timestamp, units, service type"| B
    B -->|Evaluated evidence| C(["3 · Allowance rating"])
    C -->|Exception details| R["Billing controller"]
    R -->|Decision evidence| C
    C -->|"bucket, included units, overage, rate"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Unrated event rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify plan activation
    Checked --> Proposed: Review usage mediation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept allowance rating
    Confirmed --> Reconciled: Verify unrated event rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
