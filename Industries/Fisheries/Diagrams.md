# I45 · Fisheries process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Landing and auction))
    Landing receipt
      vessel reference
      lot
      net kg
      owner
    Auction lots
      grade
      offer weight
      buyer
      accepted rate
    Seller settlement
      sold kg
      proceeds
      agreed fee
      seller due
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Landing clerk"] --> P(["Record verified landing weight"])
    U --> T(["Allocate accepted bids to distinct quantities"])
    R["Auction supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify seller settlement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Landing receipt"]) --> A["Record verified landing weight"]
    A --> B["Allocate accepted bids to distinct quantities"]
    B --> C["Reconcile auction proceeds to remaining stock"]
    C --> G{"Do auction allocations fit the landing?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Auction supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Landing clerk
    participant S as Landing receipt
    participant V as Auction lots
    participant F as Seller settlement
    actor R as Auction supervisor
    U->>S: Record verified landing weight
    S->>V: Validated landing receipt reference
    V->>V: Allocate accepted bids to distinct quantities
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate seller settlement proposal
    alt Do auction allocations fit the landing
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Landing clerk"] -->|"vessel reference, lot, net kg, owner"| A(["1 · Landing receipt"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Auction lots"])
    U -->|"grade, offer weight, buyer, accepted rate"| B
    B -->|Evaluated evidence| C(["3 · Seller settlement"])
    C -->|Exception details| R["Auction supervisor"]
    R -->|Decision evidence| C
    C -->|"sold kg, proceeds, agreed fee, seller due"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Auction sell-through"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify landing receipt
    Checked --> Proposed: Review auction lots
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept seller settlement
    Confirmed --> Reconciled: Verify auction sell-through
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
