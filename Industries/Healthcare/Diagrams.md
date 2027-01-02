# I11 · Healthcare and hospitals process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Hospital administration))
    Encounter registration
      encounter
      payer reference
      visit type
      booking
    Charge authorization
      service reference
      approved ceiling
      charge
      evidence
    Claim remittance
      claim
      payer response
      patient share
      adjustment
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Admissions officer"] --> P(["Link outpatient or inpatient administrative episode"])
    U --> T(["Check approved administrative charge"])
    R["Claims reviewer"] --> X(["Review disputed evidence"])
    R --> C(["Verify claim remittance"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Encounter registration"]) --> A["Link outpatient or inpatient administrative episode"]
    A --> B["Check approved administrative charge"]
    B --> C["Apply confirmed payer and patient allocations"]
    C --> G{"Does the allocation match the authorized charge?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Claims reviewer"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Admissions officer
    participant S as Encounter registration
    participant V as Charge authorization
    participant F as Claim remittance
    actor R as Claims reviewer
    U->>S: Link outpatient or inpatient administrative episode
    S->>V: Validated encounter registration reference
    V->>V: Check approved administrative charge
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate claim remittance proposal
    alt Does the allocation match the authorized charge
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Admissions officer"] -->|"encounter, payer reference, visit type, booking"| A(["1 · Encounter registration"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Charge authorization"])
    U -->|"service reference, approved ceiling, charge, evidence"| B
    B -->|Evaluated evidence| C(["3 · Claim remittance"])
    C -->|Exception details| R["Claims reviewer"]
    R -->|Decision evidence| C
    C -->|"claim, payer response, patient share, adjustment"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Remittance completion"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify encounter registration
    Checked --> Proposed: Review charge authorization
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept claim remittance
    Confirmed --> Reconciled: Verify remittance completion
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
