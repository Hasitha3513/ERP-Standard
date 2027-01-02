# I26 · Electricity

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Meter billing

**Decision to resolve** — Are meter continuity and effective rates verified?

Meter clerk → Billing supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I26.01 · Connection register](01-Connection-register.md) | Verify active meter installation | [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) · [M12.03 · Custody and verification](../../Assets/Custody-and-verification.md) |
| [I26.02 · Reading validation](02-Reading-validation.md) | Compare consecutive verified readings | [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) · [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) |
| [I26.03 · Tariff bands](03-Tariff-bands.md) | Price the approved consumption increment | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) |

**Additional workflow** — [Mid-period meter exchange](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Connection register**, **Reading validation** and **Tariff bands**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Estimated reads, unresolved meter changes. Start with [Estimated meter share](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A meter swap requires separate verified closing and opening segments before combining usage.
- **Related cross-module example** — [V2 journey X5](../../V2/X5-Agreement-to-recurring-revenue.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
