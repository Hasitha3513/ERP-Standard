# UC-85 · Prospect to quote

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Sales representative |
| Required evidence | Qualified opportunity and requested lines. Read the authorized revision of price lists and customer terms. |
| Decision | Discount within authority and offer valid? |
| On success | Release accepted quote revision. Deliver **accepted terms and expiry** to Sales orders. |
| On exception | Return for revised price or higher approval. Route to Sales manager. |
| Completion evidence | Quotation revisions linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Sales representative"] --> U(["Prospect to quote"])
    R["Sales manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release accepted quote revision"])
    W --> D["Sales orders"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M17.01 · Campaigns and consent](../CRM/Campaigns-and-consent.md) — CRM
2. [M17.02 · Leads and conversion](../CRM/Leads-and-conversion.md) — CRM
3. [M17.04 · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md) — CRM
4. [M17.05 · Territories and quotas](../CRM/Territories-and-quotas.md) — CRM
5. [M03.07 · Pricing and currencies](../Master-Data/Pricing-and-currencies.md) — Master-Data
6. [M18.01 · Quotations and discounts](../Sales/Quotations-and-discounts.md) — Sales
7. [M04.02 · Approval inbox](../Workflow/Approval-inbox.md) — Workflow

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Qualified opportunity and requested lines"]
    A --> B["Pricing review"]
    B --> G{"Discount within authority and offer valid?"}
    G -->|Yes| S["Release accepted quote revision"]
    G -->|No| H["Return for revised price or higher approval"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Accepted terms and expiry"])
```

## ALG-85 · Decision algorithm

1. Deduplicate a lead using verified identifiers and link a new opportunity where appropriate. Filter eligible price lists by currency, customer, date and unit.
2. Choose the highest eligible quantity break within the selected list. Reject equal-priority conflicting rules. Apply discounts in documented order and compare the total concession with authority.
3. Freeze price, quantities and expiry in the accepted revision. Convert it once using the acceptance reference. Split quota credit without duplicating sales value.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Sales representative
    participant Owner as CRM
    participant Verify as Pricing review
    participant Next as Sales orders
    User->>Owner: Qualified opportunity and requested lines
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Discount within authority and offer valid
        Owner->>Owner: Release accepted quote revision
        Owner->>Next: Accepted terms and expiry
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Return for revised price or higher approval
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Sales representative"] -->|"Qualified opportunity and requested lines"| P1(["1.0 Pricing review"])
    S1[("D1 · Price lists and customer terms")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 CRM"])
    P1 -->|"Exceptions"| R["Sales manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Quotation revisions")]
    P2 -->|"Accepted terms and expiry"| X["Sales orders"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **85-A · Worked outcome.** Ten units at 1000 less sequential discounts of 10 and 5 percent total 8550 before tax. Effective concession is 14.5 percent. A 12 percent authority requires escalation.
- **85-B · Exception.** An expired quote needs a replacement revision and new acceptance. Pipeline value does not enter booked revenue.
- **85-C · Isolation.** Repeat with the same reference in another tenant. Neither the original quotation revisions nor its totals may appear in that tenant.
- **85-D · Retry.** Redeliver the confirmed result to Sales orders. Match the original operation reference and verify that no business effect repeats.
