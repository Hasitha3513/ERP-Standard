# UC-93 · Rent to return

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Rental coordinator |
| Required evidence | Rental interval and asset class. Read the authorized revision of bookings and maintenance holds. |
| Decision | Asset free through inspection buffer? |
| On success | Confirm booking and issue handover. Deliver **confirmed serial and custody window** to Fleet handover. |
| On exception | Offer another serial or time. Route to Rental manager. |
| Completion evidence | Rental agreements linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Rental coordinator"] --> U(["Rent to return"])
    R["Rental manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Confirm booking and issue handover"])
    W --> D["Fleet handover"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M36.01 · Rental pool and rates](../Rentals/Rental-pool-and-rates.md) — Rentals
2. [M36.02 · Reservations and deposits](../Rentals/Reservations-and-deposits.md) — Rentals
3. [M36.03 · Checkout and extensions](../Rentals/Checkout-and-extensions.md) — Rentals
4. [M36.04 · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) — Rentals
5. [M25.04 · Work orders and spares](../Maintenance/Work-orders-and-spares.md) — Maintenance
6. [M10.08 · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) — Treasury

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Rental interval and asset class"]
    A --> B["Availability review"]
    B --> G{"Asset free through inspection buffer?"}
    G -->|Yes| S["Confirm booking and issue handover"]
    G -->|No| H["Offer another serial or time"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Confirmed serial and custody window"])
```

## ALG-93 · Decision algorithm

1. Represent availability as start inclusive and end exclusive. Extend occupied time by inspection buffer. Reject a candidate when its start is before another end and the other start is before its end.
2. Recheck serial and blocking repairs under the booking lock. Record checkout meter and condition. An extension runs the same conflict test against other bookings.
3. At return compare evidence. Apply only approved charges. Refund equals max of zero and deposit less applied amount. Track excess charges separately. Availability depends on inspection release.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Rental coordinator
    participant Owner as Rental desk
    participant Verify as Availability review
    participant Next as Fleet handover
    User->>Owner: Rental interval and asset class
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Asset free through inspection buffer
        Owner->>Owner: Confirm booking and issue handover
        Owner->>Next: Confirmed serial and custody window
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Offer another serial or time
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Rental coordinator"] -->|"Rental interval and asset class"| P1(["1.0 Availability review"])
    S1[("D1 · Bookings and maintenance holds")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Rental desk"])
    P1 -->|"Exceptions"| R["Rental manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Rental agreements")]
    P2 -->|"Confirmed serial and custody window"| X["Fleet handover"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **93-A · Worked outcome.** A 14:00 return with two hours of buffer blocks 15:00. At 16:00 it is eligible only if inspection passed. A 5000 deposit less 1200 applied leaves 3800 refundable.
- **93-B · Exception.** If damage is disputed, hold the asset for inspection and keep disputed amounts separate from confirmed settlement.
- **93-C · Isolation.** Repeat with the same reference in another tenant. Neither the original rental agreements nor its totals may appear in that tenant.
- **93-D · Retry.** Redeliver the confirmed result to Fleet handover. Match the original operation reference and verify that no business effect repeats.
