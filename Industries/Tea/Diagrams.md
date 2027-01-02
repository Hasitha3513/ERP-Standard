# I42 · Tea plantations process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Estate leaf accounting))
    Leaf intake
      estate
      grower
      ticket
      net kg
    Factory pooling
      delivery lot
      batch
      accepted kg
      quality status
    Grower statement
      accepted kg
      approved rate
      advances
      due
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Leaf receiving clerk"] --> P(["Weigh verified grower deliveries"])
    U --> T(["Link input lots to output batches"])
    R["Factory manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify grower statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Leaf intake"]) --> A["Weigh verified grower deliveries"]
    A --> B["Link input lots to output batches"]
    B --> C["Reconcile accepted quantities to grower payments"]
    C --> G{"Do accepted weights reconcile with grower statements?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Factory manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Leaf receiving clerk
    participant S as Leaf intake
    participant V as Factory pooling
    participant F as Grower statement
    actor R as Factory manager
    U->>S: Weigh verified grower deliveries
    S->>V: Validated leaf intake reference
    V->>V: Link input lots to output batches
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate grower statement proposal
    alt Do accepted weights reconcile with grower statements
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Leaf receiving clerk"] -->|"estate, grower, ticket, net kg"| A(["1 · Leaf intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Factory pooling"])
    U -->|"delivery lot, batch, accepted kg, quality status"| B
    B -->|Evaluated evidence| C(["3 · Grower statement"])
    C -->|Exception details| R["Factory manager"]
    R -->|Decision evidence| C
    C -->|"accepted kg, approved rate, advances, due"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Leaf acceptance"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify leaf intake
    Checked --> Proposed: Review factory pooling
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept grower statement
    Confirmed --> Reconciled: Verify leaf acceptance
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
