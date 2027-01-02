# M26 · Production planning and execution

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Manufacturing))
    M26.01 Demand and MRP
    M26.02 Bills of materials
    M26.03 Routing and capacity
    M26.04 Work orders and consumption
    M26.05 Outputs and scrap
    M26.06 Subcontracting
    M26.07 WIP and production costing
    M26.08 Finite scheduling and sequencing
```

### Related end-to-end journeys

- [40 · Design to retire](../V2/40-Design-to-retire.md)
- [50 · Forecast to plan](../V2/50-Forecast-to-plan.md)
- [70 · Plan to produce](../V2/70-Plan-to-produce.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M26.01 · Demand and MRP](Demand-and-MRP.md) | Production planner → Planning manager | Combine forecasts and firm orders | Suggest purchase or production |
| [UC-M26.02 · Bills of materials](Bills-of-materials.md) | Production engineer → Engineering manager | Define batch yield | Approve effective revision |
| [UC-M26.03 · Routing and capacity](Routing-and-capacity.md) | Production engineer → Production manager | Define work centres | Check shift capacity |
| [UC-M26.04 · Work orders and consumption](Work-orders-and-consumption.md) | Production planner → Production supervisor | Release job | Return unused inputs |
| [UC-M26.05 · Outputs and scrap](Outputs-and-scrap.md) | Shop floor operator → Production supervisor | Report good units | Release or rework |
| [UC-M26.06 · Subcontracting](Subcontracting.md) | Production buyer → Production manager | Send owned materials | Reconcile residuals |
| [UC-M26.07 · WIP and production costing](WIP-and-production-costing.md) | Cost accountant → Controller | Collect materials and labour | Post variances |
| [UC-M26.08 · Finite scheduling and sequencing](Finite-scheduling-and-sequencing.md) | Production scheduler → Production manager | Load released operations | Replan exceptions |
