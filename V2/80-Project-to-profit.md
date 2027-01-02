# UC-80 · Project to profit

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Quantity surveyor |
| Required evidence | Progress claim and prior certificate. Read the authorized revision of approved contract values. |
| Decision | Claim within approved contract ceiling? |
| On success | Certify increment and separate retention. Deliver **certified increment and retention movement** to Customer billing. |
| On exception | Refer excess claim for variation approval. Route to Contract manager. |
| Completion evidence | Certificates linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Quantity surveyor"] --> U(["Project to profit"])
    R["Contract manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Certify increment and separate retention"])
    W --> D["Customer billing"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M39.03 · Portfolio selection](../Strategy/Portfolio-selection.md) — Strategy
2. [M28.01 · Estimates and BOQ](../Projects/Estimates-and-BOQ.md) — Projects
3. [M28.02 · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md) — Projects
4. [M28.03 · Timesheets and costs](../Projects/Timesheets-and-costs.md) — Projects
5. [M28.04 · Variations](../Projects/Variations.md) — Projects
6. [M28.05 · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md) — Projects
7. [M18.06 · Customer invoicing](../Sales/Customer-invoicing.md) — Sales
8. [M08.11 · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) — Accounts

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Progress claim and prior certificate"]
    A --> B["Certification review"]
    B --> G{"Claim within approved contract ceiling?"}
    G -->|Yes| S["Certify increment and separate retention"]
    G -->|No| H["Refer excess claim for variation approval"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Certified increment and retention movement"])
```

## ALG-80 · Decision algorithm

1. Freeze the approved baseline and add only signed variations. Compare cumulative certification to the revised contract ceiling.
2. Current gross increment equals new certified cumulative value less previous certified cumulative value. Negative increments need a correction route. Apply the agreed retention basis and cap.
3. Track collectible amount, release dates and approved revenue independently. Forecast margin using expected revenue less actual and estimated remaining costs without counting open commitments twice.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Quantity surveyor
    participant Owner as Project controls
    participant Verify as Certification review
    participant Next as Customer billing
    User->>Owner: Progress claim and prior certificate
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Claim within approved contract ceiling
        Owner->>Owner: Certify increment and separate retention
        Owner->>Next: Certified increment and retention movement
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Refer excess claim for variation approval
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Quantity surveyor"] -->|"Progress claim and prior certificate"| P1(["1.0 Certification review"])
    S1[("D1 · Approved contract values")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Project controls"])
    P1 -->|"Exceptions"| R["Contract manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Certificates")]
    P2 -->|"Certified increment and retention movement"| X["Customer billing"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **80-A · Worked outcome.** Prior certification 400000, cumulative 550000 and illustrative 5 percent retention give 150000 increment, 7500 retained and 142500 collectible before other adjustments.
- **80-B · Exception.** A repeated certificate does not bill again. A disputed milestone remains visible until separately resolved.
- **80-C · Isolation.** Repeat with the same reference in another tenant. Neither the original certificates nor its totals may appear in that tenant.
- **80-D · Retry.** Redeliver the confirmed result to Customer billing. Match the original operation reference and verify that no business effect repeats.
