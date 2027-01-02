# I20 · Insurance process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Claims administration))
    Policy snapshot
      policy reference
      incident date
      version
      claimant token
    Claim assessment
      claim
      evidence
      authorized amount
      prior decision
    Settlement control
      beneficiary token
      release
      paid
      pending
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Claims handler"] --> P(["Capture coverage evidence for review"])
    U --> T(["Record the authorized assessor outcome"])
    R["Claims supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify settlement control"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Policy snapshot"]) --> A["Capture coverage evidence for review"]
    A --> B["Record the authorized assessor outcome"]
    B --> C["Match approved settlement to disbursement"]
    C --> G{"Is the proposed payout within approved authority?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Claims supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Claims handler
    participant S as Policy snapshot
    participant V as Claim assessment
    participant F as Settlement control
    actor R as Claims supervisor
    U->>S: Capture coverage evidence for review
    S->>V: Validated policy snapshot reference
    V->>V: Record the authorized assessor outcome
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate settlement control proposal
    alt Is the proposed payout within approved authority
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Claims handler"] -->|"policy reference, incident date, version, claimant token"| A(["1 · Policy snapshot"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Claim assessment"])
    U -->|"claim, evidence, authorized amount, prior decision"| B
    B -->|Evaluated evidence| C(["3 · Settlement control"])
    C -->|Exception details| R["Claims supervisor"]
    R -->|Decision evidence| C
    C -->|"beneficiary token, release, paid, pending"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Pending payout exposure"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify policy snapshot
    Checked --> Proposed: Review claim assessment
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept settlement control
    Confirmed --> Reconciled: Verify pending payout exposure
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
