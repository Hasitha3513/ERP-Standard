# I44 · Coconut plantations

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Harvest and grading

**Decision to resolve** — Does every harvested unit have one disposition?

Harvest supervisor → Trade manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I44.01 · Harvest lots](01-Harvest-lots.md) | Capture full harvested count | [M28.02 · Work breakdown and resources](../../Projects/Work-breakdown-and-resources.md) · [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) |
| [I44.02 · Grade allocation](02-Grade-allocation.md) | Separate sale grades and processing inputs | [M27.02 · Inspections](../../Quality/Inspections.md) · [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) |
| [I44.03 · Buyer packing](03-Buyer-packing.md) | Confirm whole packs and residual inventory | [M03.05 · Units and conversions](../../Master-Data/Units-and-conversions.md) · [M23.05 · Packing and staging](../../Warehouse/Packing-and-staging.md) |

**Additional workflow** — [Processing diversion](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Harvest lots**, **Grade allocation** and **Buyer packing**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Grade yield, loose balance. Start with [Whole-pack utilization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A buyer rejects one grade. Reinspect those units without reclassifying all lots.
- **Related cross-module example** — [V2 journey 70](../../V2/70-Plan-to-produce.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
