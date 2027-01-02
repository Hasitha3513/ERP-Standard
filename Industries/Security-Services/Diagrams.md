# I36 · Security service providers process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Guard service contracts))
    Post requirements
      client site
      shift
      required count
      qualification
    Duty attendance
      assignment
      actual start
      actual end
      substitute
    Service statement
      covered minutes
      gaps
      agreed rate
      exception
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Roster planner"] --> P(["Define contract coverage by interval"])
    U --> T(["Compare verified attendance with requirements"])
    R["Operations manager"] --> X(["Review disputed evidence"])
    R --> C(["Verify service statement"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Post requirements"]) --> A["Define contract coverage by interval"]
    A --> B["Compare verified attendance with requirements"]
    B --> C["Present verified service to client"]
    C --> G{"Did staffing meet the requirement throughout?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Operations manager"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Roster planner
    participant S as Post requirements
    participant V as Duty attendance
    participant F as Service statement
    actor R as Operations manager
    U->>S: Define contract coverage by interval
    S->>V: Validated post requirements reference
    V->>V: Compare verified attendance with requirements
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate service statement proposal
    alt Did staffing meet the requirement throughout
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Roster planner"] -->|"client site, shift, required count, qualification"| A(["1 · Post requirements"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Duty attendance"])
    U -->|"assignment, actual start, actual end, substitute"| B
    B -->|Evaluated evidence| C(["3 · Service statement"])
    C -->|Exception details| R["Operations manager"]
    R -->|Decision evidence| C
    C -->|"covered minutes, gaps, agreed rate, exception"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Coverage attainment"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify post requirements
    Checked --> Proposed: Review duty attendance
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept service statement
    Confirmed --> Reconciled: Verify coverage attainment
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
