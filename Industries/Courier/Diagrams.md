# I56 · Courier process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Parcel delivery))
    Parcel acceptance
      tracking ID
      origin
      service class
      COD due
    Attempt history
      parcel
      attempt
      delivery outcome
      recipient proof
    COD remittance
      parcel
      collected
      remitted
      beneficiary
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Depot coordinator"] --> P(["Issue unique parcel reference"])
    U --> T(["Record every delivery attempt"])
    R["Delivery supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify cod remittance"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Parcel acceptance"]) --> A["Issue unique parcel reference"]
    A --> B["Record every delivery attempt"]
    B --> C["Match collection and seller remittance"]
    C --> G{"Does each remitted parcel have confirmed collection?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Delivery supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Depot coordinator
    participant S as Parcel acceptance
    participant V as Attempt history
    participant F as COD remittance
    actor R as Delivery supervisor
    U->>S: Issue unique parcel reference
    S->>V: Validated parcel acceptance reference
    V->>V: Record every delivery attempt
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate cod remittance proposal
    alt Does each remitted parcel have confirmed collection
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Depot coordinator"] -->|"tracking ID, origin, service class, COD due"| A(["1 · Parcel acceptance"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Attempt history"])
    U -->|"parcel, attempt, delivery outcome, recipient proof"| B
    B -->|Evaluated evidence| C(["3 · COD remittance"])
    C -->|Exception details| R["Delivery supervisor"]
    R -->|Decision evidence| C
    C -->|"parcel, collected, remitted, beneficiary"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · First-attempt delivery"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify parcel acceptance
    Checked --> Proposed: Review attempt history
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept cod remittance
    Confirmed --> Reconciled: Verify first-attempt delivery
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
