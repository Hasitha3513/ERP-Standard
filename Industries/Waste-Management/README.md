# I47 · Waste Management

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Collection accounting

**Decision to resolve** — Is every billed collection evidenced?

Route clerk → Facility supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I47.01 · Collection manifest](01-Collection-manifest.md) | Verify contractual collection event | [M24.03 · Routes and stops](../../Transport/Routes-and-stops.md) · [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) |
| [I47.02 · Facility ticket](02-Facility-ticket.md) | Link verified facility receipts | [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) · [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) |
| [I47.03 · Service reconciliation](03-Service-reconciliation.md) | Match chargeable events to agreed terms | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) |

**Additional workflow** — [Rejected facility load](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Collection manifest**, **Facility ticket** and **Service reconciliation**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unmatched tickets, accepted mass. Start with [Acceptance rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Unmatched facilities or missing transfer evidence remain in a review queue for the responsible operator.
- **Related cross-module example** — [V2 journey 95](../../V2/95-Service-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
