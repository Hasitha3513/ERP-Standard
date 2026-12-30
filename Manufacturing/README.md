# M26 · Production planning and execution

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Planner / production supervisor

**Practical example** — [Material yield](Field-Guide.md)

## Functional scope

Demand plans, material requirements, bills of materials, routings, capacity, subcontracting, work in progress, scrap and co-products.

## Main workflow

Plan → calculate shortages → release → consume → record output → inspect → cost and close.

## Data and interfaces

- Key business fields include BOM revision, operation, work centre, work order, input lot, output lot.
- Coordinate with [Inventory](../Inventory/README.md), [Quality](../Quality/README.md), [Accounts](../Accounts/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Yield, material variance, capacity load, WIP valuation.

## Acceptance scenario M26-01

A new BOM revision does not change an already released order. Account for all scrap.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M26.01 | [Demand and MRP](Demand-and-MRP.md) | `mrp_run`, `mrp_need` | Production planner → Planning manager |
| M26.02 | [Bills of materials](Bills-of-materials.md) | `bom`, `bom_item` | Production engineer → Engineering manager |
| M26.03 | [Routing and capacity](Routing-and-capacity.md) | `work_centre`, `routing_step` | Production engineer → Production manager |
| M26.04 | [Work orders and consumption](Work-orders-and-consumption.md) | `production_order`, `production_input`, `operation_result` | Production planner → Production supervisor |
| M26.05 | [Outputs and scrap](Outputs-and-scrap.md) | `production_batch`, `production_output` | Shop floor operator → Production supervisor |
| M26.06 | [Subcontracting](Subcontracting.md) | `subcontract`, `subcontract_move` | Production buyer → Production manager |
| M26.07 | [WIP and production costing](WIP-and-production-costing.md) | `job_cost`, `cost_element` | Cost accountant → Controller |
| M26.08 | [Finite scheduling and sequencing](Finite-scheduling-and-sequencing.md) | `production_schedule`, `operation_slot` | Production scheduler → Production manager |
