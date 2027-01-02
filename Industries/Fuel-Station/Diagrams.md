# I59 · Fuel Station process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Forecourt settlement))
    Shift register
      outlet
      dispenser reference
      opening
      closing
    Sales allocation
      product
      metered units
      approved non-sale
      receipt units
    Tender handover
      cash
      card
      fleet account
      verified drop
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Shift cashier"] --> P(["Capture authorized commercial meter totals"])
    U --> T(["Compare meter change to recorded sales"])
    R["Station manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify tender handover"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Shift register"]) --> A["Capture authorized commercial meter totals"]
    A --> B["Compare meter change to recorded sales"]
    B --> C["Reconcile shift takings by method"]
    C --> G{"Do meter-based sales and receipts agree?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Station manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Shift cashier
    participant S as Shift register
    participant V as Sales allocation
    participant F as Tender handover
    actor R as Station manager
    U->>S: Capture authorized commercial meter totals
    S->>V: Validated shift register reference
    V->>V: Compare meter change to recorded sales
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate tender handover proposal
    alt Do meter-based sales and receipts agree
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Shift cashier"] -->|"outlet, dispenser reference, opening, closing"| A(["1 · Shift register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Sales allocation"])
    U -->|"product, metered units, approved non-sale, receipt units"| B
    B -->|Evaluated evidence| C(["3 · Tender handover"])
    C -->|Exception details| R["Station manager"]
    R -->|Decision evidence| C
    C -->|"cash, card, fleet account, verified drop"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Cash drawer difference"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify shift register
    Checked --> Proposed: Review sales allocation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept tender handover
    Confirmed --> Reconciled: Verify cash drawer difference
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
