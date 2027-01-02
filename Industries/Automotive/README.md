# I12 · Automotive

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Workshop service

**Decision to resolve** — Does installed quantity match approved work?

Service adviser → Workshop manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I12.01 · Vehicle intake](01-Vehicle-intake.md) | Capture condition and approved estimate | [M29.01 · Contracts and warranty](../../Service/Contracts-and-warranty.md) · [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) |
| [I12.02 · Job card](02-Job-card.md) | Track actual work and parts use | [M25.04 · Work orders and spares](../../Maintenance/Work-orders-and-spares.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I12.03 · Warranty split](03-Warranty-split.md) | Separate covered and chargeable items | [M29.04 · Parts and service billing](../../Service/Parts-and-service-billing.md) · [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) |

**Additional workflow** — [Extra repair discovery](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Vehicle intake**, **Job card** and **Warranty split**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — First visit completion, parts variance. Start with [Repeat repair rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A failed repair visit stays linked to the original warranty claim.
- **Related cross-module example** — [V2 journey 95](../../V2/95-Service-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Service](../../Service/README.md) · [Inventory](../../Inventory/README.md) · [Maintenance](../../Maintenance/README.md) · [Sales](../../Sales/README.md)

### Additional requirements

Customer vehicle history, inspections, job estimates, parts, labour and warranty.

### Pilot workflow

Receive vehicle → approve estimate → issue parts → repair → inspect → invoice.

### Acceptance test

Unused parts reverse to stores. Extra work requires customer approval before billing.
