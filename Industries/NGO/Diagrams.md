# I24 · NGOs and nonprofits process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Restricted grant delivery))
    Grant terms
      donor
      restricted purpose
      dates
      ceiling
    Cost attribution
      invoice
      project
      donor share
      evidence
    Donor report
      period
      eligible spend
      disbursement
      balance
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Programme officer"] --> P(["Map eligible project activities to grant windows"])
    U --> T(["Split shared expenses between approved grants"])
    R["Grant controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify donor report"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Grant terms"]) --> A["Map eligible project activities to grant windows"]
    A --> B["Split shared expenses between approved grants"]
    B --> C["Reconcile receipts and eligible costs"]
    C --> G{"Do assigned shares stay within eligible expenditure?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Grant controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Programme officer
    participant S as Grant terms
    participant V as Cost attribution
    participant F as Donor report
    actor R as Grant controller
    U->>S: Map eligible project activities to grant windows
    S->>V: Validated grant terms reference
    V->>V: Split shared expenses between approved grants
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate donor report proposal
    alt Do assigned shares stay within eligible expenditure
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Programme officer"] -->|"donor, restricted purpose, dates, ceiling"| A(["1 · Grant terms"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Cost attribution"])
    U -->|"invoice, project, donor share, evidence"| B
    B -->|Evaluated evidence| C(["3 · Donor report"])
    C -->|Exception details| R["Grant controller"]
    R -->|Decision evidence| C
    C -->|"period, eligible spend, disbursement, balance"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Eligible spend ratio"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify grant terms
    Checked --> Proposed: Review cost attribution
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept donor report
    Confirmed --> Reconciled: Verify eligible spend ratio
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
