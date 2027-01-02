# I17 · University process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Academic credits))
    Programme structure
      programme
      course
      prerequisite
      credits
    Term enrolment
      student
      course
      capacity
      conflict
    Results and progression
      attempt
      grade points
      credits
      status
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Faculty administrator"] --> P(["Publish the approved curriculum revision"])
    U --> T(["Check prerequisites and overlapping sessions"])
    R["Academic registrar"] --> X(["Review disputed evidence"])
    R --> C(["Verify results and progression"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Programme structure"]) --> A["Publish the approved curriculum revision"]
    A --> B["Check prerequisites and overlapping sessions"]
    B --> C["Approve transcript and progression evidence"]
    C --> G{"Are counted attempts eligible and complete?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Academic registrar"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Faculty administrator
    participant S as Programme structure
    participant V as Term enrolment
    participant F as Results and progression
    actor R as Academic registrar
    U->>S: Publish the approved curriculum revision
    S->>V: Validated programme structure reference
    V->>V: Check prerequisites and overlapping sessions
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate results and progression proposal
    alt Are counted attempts eligible and complete
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Faculty administrator"] -->|"programme, course, prerequisite, credits"| A(["1 · Programme structure"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Term enrolment"])
    U -->|"student, course, capacity, conflict"| B
    B -->|Evaluated evidence| C(["3 · Results and progression"])
    C -->|Exception details| R["Academic registrar"]
    R -->|Decision evidence| C
    C -->|"attempt, grade points, credits, status"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Credit completion"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify programme structure
    Checked --> Proposed: Review term enrolment
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept results and progression
    Confirmed --> Reconciled: Verify credit completion
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
