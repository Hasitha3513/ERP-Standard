# UC-X5 · Agreement to recurring revenue

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Contract officer |
| Required evidence | Agreement revision and usage readings. Read the authorized revision of terms and prior charges. |
| Decision | Charge interval eligible and unused? |
| On success | Release priced service interval. Deliver **approved charge components** to Customer invoicing. |
| On exception | Hold duplicate or inconsistent periods. Route to Finance controller. |
| Completion evidence | Billing cycles linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Contract officer"] --> U(["Agreement to recurring revenue"])
    R["Finance controller"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release priced service interval"])
    W --> D["Customer invoicing"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M38.01 · Customer service agreements](../Contract-Billing/Customer-service-agreements.md) — Contract-Billing
2. [M38.02 · Usage and allowances](../Contract-Billing/Usage-and-allowances.md) — Contract-Billing
3. [M38.04 · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) — Contract-Billing
4. [M38.03 · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) — Contract-Billing
5. [M18.06 · Customer invoicing](../Sales/Customer-invoicing.md) — Sales
6. [M08.11 · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) — Accounts
7. [M08.03 · Receivables](../Accounts/Receivables.md) — Accounts

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Agreement revision and usage readings"]
    A --> B["Service period review"]
    B --> G{"Charge interval eligible and unused?"}
    G -->|Yes| S["Release priced service interval"]
    G -->|No| H["Hold duplicate or inconsistent periods"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Approved charge components"])
```

## ALG-X5 · Decision algorithm

1. Use one interval convention. Convert inclusive document dates to half-open service windows at local day boundaries. Intersect active coverage with the billing window and subtract the union of authorized pauses.
2. For daily proration multiply period price by eligible days over period days. Excess units = max(0, verified usage − allowance). Add excess units × unit rate.
3. Deduplicate by customer contract, component and service interval across runs. Keep revenue recognition tied to performance evidence and keep provider subscription charges separate.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Contract officer
    participant Owner as Contract billing
    participant Verify as Service period review
    participant Next as Customer invoicing
    User->>Owner: Agreement revision and usage readings
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Charge interval eligible and unused
        Owner->>Owner: Release priced service interval
        Owner->>Next: Approved charge components
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold duplicate or inconsistent periods
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Contract officer"] -->|"Agreement revision and usage readings"| P1(["1.0 Service period review"])
    S1[("D1 · Terms and prior charges")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Contract billing"])
    P1 -->|"Exceptions"| R["Finance controller"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Billing cycles")]
    P2 -->|"Approved charge components"| X["Customer invoicing"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **X5-A · Worked outcome.** For a 30-day 3000 service, pauses covering days 2 through 4 and 4 through 6 exclude five distinct days. Base charge is 2500. Usage 120 less 100 included at 2 adds 40, total 2540 before tax.
- **X5-B · Exception.** Late usage after issue requires a linked adjustment. Do not rerun an already invoiced interval as a fresh charge.
- **X5-C · Isolation.** Repeat with the same reference in another tenant. Neither the original billing cycles nor its totals may appear in that tenant.
- **X5-D · Retry.** Redeliver the confirmed result to Customer invoicing. Match the original operation reference and verify that no business effect repeats.
