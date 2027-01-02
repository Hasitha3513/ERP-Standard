# UC-65 · Order to cash

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Billing clerk |
| Required evidence | Order and delivery reference. Read the authorized revision of accepted deliveries. |
| Decision | Quantity eligible and tax rule approved? |
| On success | Issue invoice against remaining acceptance. Deliver **invoice and customer balance** to Accounts receivable. |
| On exception | Hold unverified or duplicate quantities. Route to Finance manager. |
| Completion evidence | Issued invoices linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Billing clerk"] --> U(["Order to cash"])
    R["Finance manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Issue invoice against remaining acceptance"])
    W --> D["Accounts receivable"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M17.04 · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md) — CRM
2. [M18.01 · Quotations and discounts](../Sales/Quotations-and-discounts.md) — Sales
3. [M18.03 · Credit control](../Sales/Credit-control.md) — Sales
4. [M18.04 · Orders and backorders](../Sales/Orders-and-backorders.md) — Sales
5. [M22.03 · Reservations](../Inventory/Reservations.md) — Inventory
6. [M24.05 · Proof of delivery](../Transport/Proof-of-delivery.md) — Transport
7. [M09.02 · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md) — Tax
8. [M18.06 · Customer invoicing](../Sales/Customer-invoicing.md) — Sales
9. [M10.08 · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) — Treasury
10. [M08.03 · Receivables](../Accounts/Receivables.md) — Accounts
11. [M18.07 · Returns and credit notes](../Sales/Returns-and-credit-notes.md) — Sales

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Order and delivery reference"]
    A --> B["Delivery verification"]
    B --> G{"Quantity eligible and tax rule approved?"}
    G -->|Yes| S["Issue invoice against remaining acceptance"]
    G -->|No| H["Hold unverified or duplicate quantities"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Invoice and customer balance"])
```

## ALG-65 · Decision algorithm

1. Verify price revision and available credit before confirmation. For this example ownership and billing follow customer acceptance. Reserve stock without recognizing a sale.
2. Lock the source lines. Eligible quantity equals cumulative accepted units less quantities already invoiced against those acceptances. A return credit does not automatically reopen billing eligibility.
3. Calculate approved line values, charges and tax. Post once. Outstanding equals issued gross less allocated receipts and applicable credits. Keep unapplied cash separate.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Billing clerk
    participant Owner as Sales
    participant Verify as Delivery verification
    participant Next as Accounts receivable
    User->>Owner: Order and delivery reference
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Quantity eligible and tax rule approved
        Owner->>Owner: Issue invoice against remaining acceptance
        Owner->>Next: Invoice and customer balance
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold unverified or duplicate quantities
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Billing clerk"] -->|"Order and delivery reference"| P1(["1.0 Delivery verification"])
    S1[("D1 · Accepted deliveries")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Sales"])
    P1 -->|"Exceptions"| R["Finance manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Issued invoices")]
    P2 -->|"Invoice and customer balance"| X["Accounts receivable"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **65-A · Worked outcome.** Deliver four at 1000 before tax, collect 3000 and credit one for 1000. Outstanding is zero. A fifth refused item never enters the invoice.
- **65-B · Exception.** A price-only credit leaves stock unchanged. A physical return goes through inspection. Duplicate receipt references must not reduce the balance twice.
- **65-C · Isolation.** Repeat with the same reference in another tenant. Neither the original issued invoices nor its totals may appear in that tenant.
- **65-D · Retry.** Redeliver the confirmed result to Accounts receivable. Match the original operation reference and verify that no business effect repeats.
