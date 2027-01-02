# I04 · Apparel

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Style production

**Decision to resolve** — Can each carton meet the exact ratio?

Merchandiser → Production manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I04.01 · Buyer matrix](01-Buyer-matrix.md) | Freeze the accepted size breakdown | [M34.02 · Design revisions](../../Product-Lifecycle/Design-revisions.md) · [M03.04 · Products and variants](../../Master-Data/Products-and-variants.md) |
| [I04.02 · Cut bundles](02-Cut-bundles.md) | Trace fabric into sewing bundles | [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) · [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) |
| [I04.03 · Ratio packing](03-Ratio-packing.md) | Build buyer-specific assortment | [M27.02 · Inspections](../../Quality/Inspections.md) · [M23.05 · Packing and staging](../../Warehouse/Packing-and-staging.md) |

**Additional workflow** — [Buyer size amendment](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Buyer matrix**, **Cut bundles** and **Ratio packing**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Ratio compliance, fabric yield. Start with [Fabric utilization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A carton of eight with the wrong size mix must be reopened and rescanned.
- **Related cross-module example** — [V2 journey 70](../../V2/70-Plan-to-produce.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Manufacturing](../../Manufacturing/README.md) · [Procurement](../../Procurement/README.md) · [Quality](../../Quality/README.md) · [Trade](../../Trade/README.md)

### Additional requirements

Style, colour and size matrix, fabric rolls, dye lots, cutting plans, sewing lines and buyer inspections.

### Pilot workflow

Sample → buyer approval → cut → sew → inspect → pack by ratio → export.

### Acceptance test

Reject wrong size mix despite correct carton total. Trace defects to fabric roll and production line.
