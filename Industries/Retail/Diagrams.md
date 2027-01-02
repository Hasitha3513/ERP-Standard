# I01 · Retail process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Outlet trading))
    Price book
      outlet
      barcode
      pack size
      effective price
    Tender split
      receipt
      method
      paid
      change
    Exchange
      original line
      returned units
      refund
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Cashier"] --> P(["Resolve scanned pack and promotion"])
    U --> T(["Verify cash and card totals"])
    R["Store manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify exchange"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Price book"]) --> A["Resolve scanned pack and promotion"]
    A --> B["Verify cash and card totals"]
    B --> C["Restore inspected items and reconcile drawer"]
    C --> G{"Do confirmed tenders cover the basket?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Store manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Cashier
    participant S as Price book
    participant V as Tender split
    participant F as Exchange
    actor R as Store manager
    U->>S: Resolve scanned pack and promotion
    S->>V: Validated price book reference
    V->>V: Verify cash and card totals
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate exchange proposal
    alt Do confirmed tenders cover the basket
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Cashier"] -->|"outlet, barcode, pack size, effective price"| A(["1 · Price book"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Tender split"])
    U -->|"receipt, method, paid, change"| B
    B -->|Evaluated evidence| C(["3 · Exchange"])
    C -->|Exception details| R["Store manager"]
    R -->|Decision evidence| C
    C -->|"original line, returned units, refund"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Drawer difference"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify price book
    Checked --> Proposed: Review tender split
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept exchange
    Confirmed --> Reconciled: Verify drawer difference
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
