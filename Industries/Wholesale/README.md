# I54 · Wholesale

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Bulk order pricing

**Decision to resolve** — Does exposure remain within the customer limit?

Account executive → Credit manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I54.01 · Trade terms](01-Trade-terms.md) | Select active wholesale terms | [M03.05 · Units and conversions](../../Master-Data/Units-and-conversions.md) · [M03.07 · Pricing and currencies](../../Master-Data/Pricing-and-currencies.md) |
| [I54.02 · Credit reservation](02-Credit-reservation.md) | Reserve exposure for confirmed orders | [M18.03 · Credit control](../../Sales/Credit-control.md) · [M18.04 · Orders and backorders](../../Sales/Orders-and-backorders.md) |
| [I54.03 · Bulk fulfilment](03-Bulk-fulfilment.md) | Invoice accepted quantities at agreed rates | [M18.05 · Fulfilment and delivery](../../Sales/Fulfilment-and-delivery.md) · [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) |

**Additional workflow** — [Pack-size revision](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Trade terms**, **Credit reservation** and **Bulk fulfilment**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Credit holds, open carton equivalents. Start with [Unit fill rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Partial delivery consumes existing exposure instead of reserving the full order again.
- **Related cross-module example** — [V2 journey 65](../../V2/65-Order-to-cash.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
