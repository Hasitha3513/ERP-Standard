# I27 · Water

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## District water accounting

**Decision to resolve** — Are all readings on the same basis?

Meter analyst → District manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I27.01 · Zone register](01-Zone-register.md) | Define a consistent measurement boundary | [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) · [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) |
| [I27.02 · Consumption aggregation](02-Consumption-aggregation.md) | Normalize verified consumption to one unit | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) |
| [I27.03 · District variance](03-District-variance.md) | Compare accounted use and supply | [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) · [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) |

**Additional workflow** — [District boundary change](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Zone register**, **Consumption aggregation** and **District variance**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unaccounted volume, reading completeness. Start with [Unexplained inflow share](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A missing inlet read makes the variance provisional. Do not report a fabricated zero.
- **Related cross-module example** — [V2 journey 90](../../V2/90-Record-to-report.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
