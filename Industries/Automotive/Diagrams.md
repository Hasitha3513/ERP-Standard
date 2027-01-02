# I12 · Automotive process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Workshop service))
    Vehicle intake
      vehicle
      odometer
      customer concern
      estimate
    Job card
      technician
      labour hours
      issued parts
      returned parts
    Warranty split
      covered lines
      customer lines
      claim
      handover
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Service adviser"] --> P(["Capture condition and approved estimate"])
    U --> T(["Track actual work and parts use"])
    R["Workshop manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify warranty split"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Vehicle intake"]) --> A["Capture condition and approved estimate"]
    A --> B["Track actual work and parts use"]
    B --> C["Separate covered and chargeable items"]
    C --> G{"Does installed quantity match approved work?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Workshop manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Service adviser
    participant S as Vehicle intake
    participant V as Job card
    participant F as Warranty split
    actor R as Workshop manager
    U->>S: Capture condition and approved estimate
    S->>V: Validated vehicle intake reference
    V->>V: Track actual work and parts use
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate warranty split proposal
    alt Does installed quantity match approved work
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Service adviser"] -->|"vehicle, odometer, customer concern, estimate"| A(["1 · Vehicle intake"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Job card"])
    U -->|"technician, labour hours, issued parts, returned parts"| B
    B -->|Evaluated evidence| C(["3 · Warranty split"])
    C -->|Exception details| R["Workshop manager"]
    R -->|Decision evidence| C
    C -->|"covered lines, customer lines, claim, handover"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Repeat repair rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify vehicle intake
    Checked --> Proposed: Review job card
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept warranty split
    Confirmed --> Reconciled: Verify repeat repair rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
