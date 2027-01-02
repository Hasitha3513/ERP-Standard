# UC-X2 · Online checkout to settlement

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Channel operator |
| Required evidence | Gateway event and cart reference. Read the authorized revision of reservations and payment events. |
| Decision | Capture confirmed and stock secured? |
| On success | Release order for shipment. Deliver **paid order and allocation reference** to Order fulfilment. |
| On exception | Hold late or disputed payment. Route to Finance reviewer. |
| Completion evidence | Payment outcomes linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Channel operator"] --> U(["Online checkout to settlement"])
    R["Finance reviewer"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release order for shipment"])
    W --> D["Order fulfilment"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M20.02 · Cart and checkout](../E-Commerce/Cart-and-checkout.md) — E-Commerce
2. [M20.03 · Gateway payments and refunds](../E-Commerce/Gateway-payments-and-refunds.md) — E-Commerce
3. [M20.04 · Marketplace orders](../E-Commerce/Marketplace-orders.md) — E-Commerce
4. [M33.02 · Webhooks and events](../Integrations/Webhooks-and-events.md) — Integrations
5. [M18.04 · Orders and backorders](../Sales/Orders-and-backorders.md) — Sales
6. [M20.05 · Settlement fees](../E-Commerce/Settlement-fees.md) — E-Commerce
7. [M20.06 · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) — E-Commerce
8. [M10.05 · Bank reconciliation](../Treasury/Bank-reconciliation.md) — Treasury

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Gateway event and cart reference"]
    A --> B["Payment verification"]
    B --> G{"Capture confirmed and stock secured?"}
    G -->|Yes| S["Release order for shipment"]
    G -->|No| H["Hold late or disputed payment"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Paid order and allocation reference"])
```

## ALG-X2 · Decision algorithm

1. Validate the provider event and deduplicate by account and event reference. Track authorization, capture, refund and dispute as distinct facts. Reconcile out-of-order events to the authoritative status.
2. If the hold is expired, try an authorized replacement allocation. A confirmed payment without stock needs a customer resolution or refund. Never silently fulfill from an expired hold.
3. Compare payout with captures less refunds, separately identified fees and confirmed adjustments. Investigate unmatched deposits instead of applying a second capture.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Channel operator
    participant Owner as Online orders
    participant Verify as Payment verification
    participant Next as Order fulfilment
    User->>Owner: Gateway event and cart reference
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Capture confirmed and stock secured
        Owner->>Owner: Release order for shipment
        Owner->>Next: Paid order and allocation reference
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold late or disputed payment
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Channel operator"] -->|"Gateway event and cart reference"| P1(["1.0 Payment verification"])
    S1[("D1 · Reservations and payment events")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Online orders"])
    P1 -->|"Exceptions"| R["Finance reviewer"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Payment outcomes")]
    P2 -->|"Paid order and allocation reference"| X["Order fulfilment"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **X2-A · Worked outcome.** Capture 10000, refund 1500 and fee 250 predict 8250 deposited. A duplicate capture notification leaves 8250 expected.
- **X2-B · Exception.** If the bank shows 8000, keep 250 unexplained and match the provider statement before posting an adjustment.
- **X2-C · Isolation.** Repeat with the same reference in another tenant. Neither the original payment outcomes nor its totals may appear in that tenant.
- **X2-D · Retry.** Redeliver the confirmed result to Order fulfilment. Match the original operation reference and verify that no business effect repeats.
