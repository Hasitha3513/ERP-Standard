# I47 · Waste Management process views

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## 1 · Mind map

```mermaid
mindmap
  root((Collection accounting))
    Collection manifest
      customer
      route
      material class
      collection ID
    Facility ticket
      load
      facility
      inbound mass
      rejected mass
    Service reconciliation
      accepted quantity
      fee basis
      exceptions
      invoice
```

## 2 · Use cases

```mermaid
flowchart LR
    U["Route clerk"] --> P(["Verify contractual collection event"])
    U --> T(["Link verified facility receipts"])
    R["Facility supervisor"] --> X(["Review disputed evidence"])
    R --> C(["Verify service reconciliation"])
    T -.->|exception| X
```

## 3 · Activity

The three stage actions prepare a proposal. Apply each stage control before any external effect. The final decision controls closure.

```mermaid
flowchart TD
    S(["Collection manifest"]) --> A["Verify contractual collection event"]
    A --> B["Link verified facility receipts"]
    B --> C["Match chargeable events to agreed terms"]
    C --> G{"Is every billed collection evidenced?"}
    G -->|Yes| D(["Confirm authorized outcome"])
    G -->|No| R["Hold and review with Facility supervisor"]
    R --> T{"Source corrected?"}
    T -->|Yes| A
    T -->|No| H(["Open exception"])
```

## 4 · Sequence

```mermaid
sequenceDiagram
    actor U as Route clerk
    participant S as Collection manifest
    participant V as Facility ticket
    participant F as Service reconciliation
    actor R as Facility supervisor
    U->>S: Verify contractual collection event
    S->>V: Validated collection manifest reference
    V->>V: Link verified facility receipts
    V->>F: Scoped evidence and source revision
    F->>F: Evaluate service reconciliation proposal
    alt Is every billed collection evidenced
        F-->>U: Confirm authorized result
    else Evidence missing or conflicting
        F->>R: Request decision with evidence
        R-->>U: Reason and required correction
    end
```

## 5 · Data flow

```mermaid
flowchart LR
    U["Route clerk"] -->|"customer, route, material class, collection ID"| A(["1 · Collection manifest"])
    A -->|Validated source| D[("Source history")]
    D -->|Current revision| B(["2 · Facility ticket"])
    U -->|"load, facility, inbound mass, rejected mass"| B
    B -->|Evaluated evidence| C(["3 · Service reconciliation"])
    C -->|Exception details| R["Facility supervisor"]
    R -->|Decision evidence| C
    C -->|"accepted quantity, fee basis, exceptions, invoice"| F[("Authorized results")]
    F -->|Scoped outcomes| P(["4 · Acceptance rate"])
    P -->|Measure and cutoff| R
```

## 6 · Case states

```mermaid
stateDiagram-v2
    [*] --> Captured
    Captured --> Checked: Verify collection manifest
    Checked --> Proposed: Review facility ticket
    Proposed --> Held: Missing evidence
    Held --> Captured: Revised source
    Held --> Rejected: Decision recorded
    Proposed --> Confirmed: Accept service reconciliation
    Confirmed --> Reconciled: Verify acceptance rate
    Reconciled --> [*]
    Rejected --> [*]
```

An exception after confirmation starts a linked correction. It does not remove the original outcome. The state view models review of one case, separate from the lifecycle of an asset, employee, contract or account. See [diagram conventions](../../V2/Model-Guide.md).
