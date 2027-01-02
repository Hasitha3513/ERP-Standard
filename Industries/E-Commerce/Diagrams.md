# I49 · E Commerce process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Online order settlement))
    Basket hold
      channel
      cart
      reserved units
      expiry
    Gateway event
      provider
      event ID
      order
      amount
    Payout match
      payout
      captured amount
      refund
      fees
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Channel operator"] --> P(["Reserve eligible catalogue quantities"])
    U --> T(["Verify and deduplicate payment events"])
    R["Settlement reviewer"] --> X(["Review disputed evidence"])
    R --> C(["Verify payout match"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Basket hold"]) --> A["Reserve eligible catalogue quantities"]
    A --> B["Verify and deduplicate payment events"]
    B --> C["Match expected deposit to bank statement"]
    C --> G{"Do captured payments and payout adjustments reconcile?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Settlement reviewer"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Channel operator
    participant S as Basket hold
    participant V as Gateway event
    participant F as Payout match
    actor R as Settlement reviewer
    U->>S: Reserve eligible catalogue quantities
    S->>V: Validated basket hold reference
    V->>V: Verify and deduplicate payment events
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate payout match proposal
    alt Do captured payments and payout adjustments reconcile
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Channel operator"] -->|"channel, cart, reserved units, expiry"| A(["1 · Basket hold"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Gateway event"])
    U -->|"provider, event ID, order, amount"| B
    B -->|Evaluated evidence| C(["3 · Payout match"])
    C -->|Exception details| R["Settlement reviewer"]
    R -->|Decision evidence| C
    C -->|"payout, captured amount, refund, fees"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Payout realization"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify basket hold
    Checked --> Proposed: Review gateway event
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept payout match
    Confirmed --> Reconciled: Verify payout realization
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
