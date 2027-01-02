# I13 · General manufacturing

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Discrete production

**Decision to resolve** — Can all material and output quantities reconcile?

Production planner → Plant manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I13.01 · Production baseline](01-Production-baseline.md) | Select the effective recipe and route | [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) · [M26.03 · Routing and capacity](../../Manufacturing/Routing-and-capacity.md) |
| [I13.02 · Material netting](02-Material-netting.md) | Aggregate shared component demand | [M26.01 · Demand and MRP](../../Manufacturing/Demand-and-MRP.md) · [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) |
| [I13.03 · Job close](03-Job-close.md) | Reconcile work in progress | [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) · [M26.07 · WIP and production costing](../../Manufacturing/WIP-and-production-costing.md) |

**Additional workflow** — [Shared component demand](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Production baseline**, **Material netting** and **Job close**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unit cost, production variance. Start with [First-pass yield](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Zero accepted output keeps the job in exception review for cost disposition.
- **Related cross-module example** — [V2 journey 70](../../V2/70-Plan-to-produce.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Manufacturing](../../Manufacturing/README.md) · [Inventory](../../Inventory/README.md) · [Quality](../../Quality/README.md) · [Maintenance](../../Maintenance/README.md)

### Additional requirements

Work centres, capacity calendars, multi-level BOMs, material planning and job costing.

### Pilot workflow

Forecast → plan → procure → consume → inspect → cost → dispatch.

### Acceptance test

A machine outage reschedules affected jobs. Verify WIP and finished cost using T04.
