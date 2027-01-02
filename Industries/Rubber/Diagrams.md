# I43 · Rubber plantations process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Rubber purchase settlement))
    Grower receipt
      grower
      batch
      wet mass
      container tare
    Quality evidence
      lot
      approved fraction
      certificate
      revision
    Settlement weight
      net mass
      equivalent mass
      rate
      adjustment
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Receiving clerk"] --> P(["Record net delivered quantity"])
    U --> T(["Match an externally approved measurement"])
    R["Quality reviewer"] --> X(["Review disputed evidence"])
    R --> C(["Verify settlement weight"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Grower receipt"]) --> A["Record net delivered quantity"]
    A --> B["Match an externally approved measurement"]
    B --> C["Compute the contract-defined payable quantity"]
    C --> G{"Does each lot have a verified measurement?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Quality reviewer"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Receiving clerk
    participant S as Grower receipt
    participant V as Quality evidence
    participant F as Settlement weight
    actor R as Quality reviewer
    U->>S: Record net delivered quantity
    S->>V: Validated grower receipt reference
    V->>V: Match an externally approved measurement
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate settlement weight proposal
    alt Does each lot have a verified measurement
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Receiving clerk"] -->|"grower, batch, wet mass, container tare"| A(["1 · Grower receipt"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Quality evidence"])
    U -->|"lot, approved fraction, certificate, revision"| B
    B -->|Evaluated evidence| C(["3 · Settlement weight"])
    C -->|Exception details| R["Quality reviewer"]
    R -->|Decision evidence| C
    C -->|"net mass, equivalent mass, rate, adjustment"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Certificate completeness"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify grower receipt
    Checked --> Proposed: Review quality evidence
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept settlement weight
    Confirmed --> Reconciled: Verify certificate completeness
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
