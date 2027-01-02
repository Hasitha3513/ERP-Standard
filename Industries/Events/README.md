# I38 · Events

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Ticketed events

**Decision to resolve** — Are valid tickets within sellable capacity?

Box office agent → Event controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I38.01 · Seat plan](01-Seat-plan.md) | Freeze the approved commercial seat plan | [M20.01 · Online catalogue](../../E-Commerce/Online-catalogue.md) · [M35.04 · Available to promise](../../Planning/Available-to-promise.md) |
| [I38.02 · Ticket hold](02-Ticket-hold.md) | Convert valid holds to issued tickets | [M20.02 · Cart and checkout](../../E-Commerce/Cart-and-checkout.md) · [M20.03 · Gateway payments and refunds](../../E-Commerce/Gateway-payments-and-refunds.md) |
| [I38.03 · Entry reconciliation](03-Entry-reconciliation.md) | Count distinct admitted tickets | [M33.02 · Webhooks and events](../../Integrations/Webhooks-and-events.md) · [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) |

**Additional workflow** — [Admission during network outage](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Seat plan**, **Ticket hold** and **Entry reconciliation**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unused seats, duplicate admissions. Start with [Attendance conversion](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Late payment for a released seat requires a fresh allocation or refund review.
- **Related cross-module example** — [V2 journey 65](../../V2/65-Order-to-cash.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
