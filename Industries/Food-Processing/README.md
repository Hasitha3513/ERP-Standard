# I05 · Food Processing

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Batch traceability

**Decision to resolve** — Are all affected units traceable?

Batch recorder → Quality lead · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I05.01 · Material intake](01-Material-intake.md) | Record verified incoming lots | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) |
| [I05.02 · Batch genealogy](02-Batch-genealogy.md) | Connect all consumed lots to outputs | [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) · [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) |
| [I05.03 · Recall accounting](03-Recall-accounting.md) | Account for affected shipments | [M27.02 · Inspections](../../Quality/Inspections.md) · [M27.04 · Lot recalls](../../Quality/Lot-recalls.md) |

**Additional workflow** — [Split and recombined lots](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Material intake**, **Batch genealogy** and **Recall accounting**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Trace coverage, outstanding recall units. Start with [Recall coverage](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Missing supplier lot evidence keeps affected stock on hold for the quality owner.
- **Related cross-module example** — [V2 journey 40](../../V2/40-Design-to-retire.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Manufacturing](../../Manufacturing/README.md) · [Quality](../../Quality/README.md) · [Warehouse](../../Warehouse/README.md) · [Sales](../../Sales/README.md)

### Additional requirements

Recipes, batch yield, expiry, cold chain logs, waste and recalls.

### Pilot workflow

Receive lot → inspect → process → label → release → dispatch by expiry.

### Acceptance test

Hold one ingredient lot and identify every affected finished batch, shipment and remaining quantity.
