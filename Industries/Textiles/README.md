# I32 · Textiles

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Fabric roll accounting

**Decision to resolve** — Are usable metres supported by inspections?

Production clerk → Mill supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I32.01 · Yarn allocation](01-Yarn-allocation.md) | Track material by production batch | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) |
| [I32.02 · Roll inspection](02-Roll-inspection.md) | Record defect intervals | [M27.01 · Specifications and sampling](../../Quality/Specifications-and-sampling.md) · [M27.02 · Inspections](../../Quality/Inspections.md) |
| [I32.03 · Grade release](03-Grade-release.md) | Release conforming length by grade | [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) · [M22.03 · Reservations](../../Inventory/Reservations.md) |

**Additional workflow** — [Roll splitting](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Yarn allocation**, **Roll inspection** and **Grade release**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Usable metres, grade yield. Start with [Grade yield](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A revised roll measurement requires rechecking allocations already promised.
- **Related cross-module example** — [V2 journey 70](../../V2/70-Plan-to-produce.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
