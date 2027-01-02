# I26 · Electricity process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Meter billing))
    Connection register
      premise
      meter serial
      multiplier
      start reading
    Reading validation
      meter
      reading date
      previous
      current
    Tariff bands
      period
      band width
      unit price
      consumption
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Meter clerk"] --> P(["Verify active meter installation"])
    U --> T(["Compare consecutive verified readings"])
    R["Billing supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify tariff bands"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Connection register"]) --> A["Verify active meter installation"]
    A --> B["Compare consecutive verified readings"]
    B --> C["Price the approved consumption increment"]
    C --> G{"Are meter continuity and effective rates verified?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Billing supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Meter clerk
    participant S as Connection register
    participant V as Reading validation
    participant F as Tariff bands
    actor R as Billing supervisor
    U->>S: Verify active meter installation
    S->>V: Validated connection register reference
    V->>V: Compare consecutive verified readings
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate tariff bands proposal
    alt Are meter continuity and effective rates verified
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Meter clerk"] -->|"premise, meter serial, multiplier, start reading"| A(["1 · Connection register"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Reading validation"])
    U -->|"meter, reading date, previous, current"| B
    B -->|Evaluated evidence| C(["3 · Tariff bands"])
    C -->|Exception details| R["Billing supervisor"]
    R -->|Decision evidence| C
    C -->|"period, band width, unit price, consumption"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Estimated meter share"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify connection register
    Checked --> Proposed: Review reading validation
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept tariff bands
    Confirmed --> Reconciled: Verify estimated meter share
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
