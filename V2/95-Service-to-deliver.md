# UC-95 · Service to deliver

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Field engineer |
| Required evidence | Signed visit and parts list. Read the authorized revision of coverage and job evidence. |
| Decision | Entitlement and charges verified? |
| On success | Close visit and release uncovered lines. Deliver **customer charge and warranty allocation** to Customer billing. |
| On exception | Request coverage or signoff evidence. Route to Service manager. |
| Completion evidence | Service charges linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Field engineer"] --> U(["Service to deliver"])
    R["Service manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Close visit and release uncovered lines"])
    W --> D["Customer billing"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M29.01 · Contracts and warranty](../Service/Contracts-and-warranty.md) — Service
2. [M29.02 · Tickets and SLAs](../Service/Tickets-and-SLAs.md) — Service
3. [M29.03 · Field visits and dispatch](../Service/Field-visits-and-dispatch.md) — Service
4. [M22.02 · Stock ledger](../Inventory/Stock-ledger.md) — Inventory
5. [M29.04 · Parts and service billing](../Service/Parts-and-service-billing.md) — Service
6. [M38.03 · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) — Contract-Billing
7. [M18.06 · Customer invoicing](../Sales/Customer-invoicing.md) — Sales

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Signed visit and parts list"]
    A --> B["Warranty review"]
    B --> G{"Entitlement and charges verified?"}
    G -->|Yes| S["Close visit and release uncovered lines"]
    G -->|No| H["Request coverage or signoff evidence"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Customer charge and warranty allocation"])
```

## ALG-95 · Decision algorithm

1. Verify contract and installed serial at incident time. Reserve the technician after checking travel, skill and existing assignments.
2. For each labour or part line distinguish full cost, covered share, previously billed quantity and approved customer amount. Post actual parts movement even when the customer owes nothing.
3. Link customer signoff to the visit revision. Bill eligible uncovered items once. Exclude amounts included in a recurring service agreement and reconcile warranty claims separately.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Field engineer
    participant Owner as Service desk
    participant Verify as Warranty review
    participant Next as Customer billing
    User->>Owner: Signed visit and parts list
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Entitlement and charges verified
        Owner->>Owner: Close visit and release uncovered lines
        Owner->>Next: Customer charge and warranty allocation
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Request coverage or signoff evidence
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Field engineer"] -->|"Signed visit and parts list"| P1(["1.0 Warranty review"])
    S1[("D1 · Coverage and job evidence")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Service desk"])
    P1 -->|"Exceptions"| R["Service manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Service charges")]
    P2 -->|"Customer charge and warranty allocation"| X["Customer billing"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **95-A · Worked outcome.** A 3000 covered labour charge plus 4000 uncovered parts yields 4000 customer liability before tax. A duplicate signed visit does not consume a second set of parts.
- **95-B · Exception.** If service fails and a return visit is needed, preserve the first visit and decide whether follow-up work is billable under the original incident.
- **95-C · Isolation.** Repeat with the same reference in another tenant. Neither the original service charges nor its totals may appear in that tenant.
- **95-D · Retry.** Redeliver the confirmed result to Customer billing. Match the original operation reference and verify that no business effect repeats.
