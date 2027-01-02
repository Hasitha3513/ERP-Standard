# I53 · Vehicle fleets process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Vehicle economics))
    Vehicle availability
      registration
      driver
      assignment
      service block
    Trip log
      odometer start
      end
      fuel
      route
    Cost comparison
      eligible expense
      distance
      period
      vehicle class
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Fleet officer"] --> P(["Confirm eligible planned usage"])
    U --> T(["Validate consecutive meter readings"])
    R["Transport controller"] --> X(["Review disputed evidence"])
    R --> C(["Verify cost comparison"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Vehicle availability"]) --> A["Confirm eligible planned usage"]
    A --> B["Validate consecutive meter readings"]
    B --> C["Compute weighted operating cost"]
    C --> G{"Is eligible distance positive and complete?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Transport controller"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Fleet officer
    participant S as Vehicle availability
    participant V as Trip log
    participant F as Cost comparison
    actor R as Transport controller
    U->>S: Confirm eligible planned usage
    S->>V: Validated vehicle availability reference
    V->>V: Validate consecutive meter readings
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate cost comparison proposal
    alt Is eligible distance positive and complete
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Fleet officer"] -->|"registration, driver, assignment, service block"| A(["1 · Vehicle availability"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Trip log"])
    U -->|"odometer start, end, fuel, route"| B
    B -->|Evaluated evidence| C(["3 · Cost comparison"])
    C -->|Exception details| R["Transport controller"]
    R -->|Decision evidence| C
    C -->|"eligible expense, distance, period, vehicle class"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Fleet availability"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify vehicle availability
    Checked --> Proposed: Review trip log
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept cost comparison
    Confirmed --> Reconciled: Verify fleet availability
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
