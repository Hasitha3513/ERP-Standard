# I16 · Pharmacy process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Dispensing administration))
    Prescription intake
      restricted reference
      issuer
      review state
      expiry
    Batch issue
      product
      lot
      released units
      request reference
    Partial fulfilment
      authorization
      issued units
      remaining
      receipt
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Dispensing clerk"] --> P(["Record the external authorization reference"])
    U --> T(["Allocate only authorized quantities from eligible lots"])
    R["Authorized pharmacist"] --> X(["Review disputed evidence"])
    R --> C(["Verify partial fulfilment"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Prescription intake"]) --> A["Record the external authorization reference"]
    A --> B["Allocate only authorized quantities from eligible lots"]
    B --> C["Record actual issue and remaining permission"]
    C --> G{"Is the issue within the verified authorization?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Authorized pharmacist"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Dispensing clerk
    participant S as Prescription intake
    participant V as Batch issue
    participant F as Partial fulfilment
    actor R as Authorized pharmacist
    U->>S: Record the external authorization reference
    S->>V: Validated prescription intake reference
    V->>V: Allocate only authorized quantities from eligible lots
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate partial fulfilment proposal
    alt Is the issue within the verified authorization
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Dispensing clerk"] -->|"restricted reference, issuer, review state, expiry"| A(["1 · Prescription intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Batch issue"])
    U -->|"product, lot, released units, request reference"| B
    B -->|Evaluated evidence| C(["3 · Partial fulfilment"])
    C -->|Exception details| R["Authorized pharmacist"]
    R -->|Decision evidence| C
    C -->|"authorization, issued units, remaining, receipt"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Near-expiry stock"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify prescription intake
    Checked --> Proposed: Review batch issue
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept partial fulfilment
    Confirmed --> Reconciled: Verify near-expiry stock
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
