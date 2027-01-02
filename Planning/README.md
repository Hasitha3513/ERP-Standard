# M35 · Demand and supply planning

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Demand planner / operations director

## Functional scope

Forecast accuracy and bias by horizon • Demand and capacity gap by family • Buffer coverage and surplus suggestions • Promised dates and at-risk commitments.

## Main workflow

Demand forecasts → Sales and operations planning → Safety stock and sourcing → Available to promise.

## Data and interfaces

[Sales](../Sales/README.md) · [Inventory](../Inventory/README.md) · [Manufacturing](../Manufacturing/README.md) · [Procurement](../Procurement/README.md)

Compare forecast, confirmed orders, constrained supply and shortages by item, site and week.

## Acceptance scenario M35-01

Forecast 100 includes 60 confirmed units. A further independent project needs 15. Demand is 115, not 175. With supply of 90, flag 25. Reconcile published demand and constrained quantities to the MRP inputs.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M35.01 | [Demand forecasts](Demand-forecasts.md) | `demand_plan`, `forecast_bucket` | Demand planner → Sales lead |
| M35.02 | [Sales and operations planning](Sales-and-operations-planning.md) | `planning_cycle`, `planning_gap` | Supply planner → Operations director |
| M35.03 | [Safety stock and sourcing](Safety-stock-and-sourcing.md) | `supply_policy`, `supply_option` | Supply planner → Inventory manager |
| M35.04 | [Available to promise](Available-to-promise.md) | `promise_request`, `promise_slice` | Order planner → Sales manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Planning))
    M35.01 Demand forecasts
    M35.02 Sales and operations planning
    M35.03 Safety stock and sourcing
    M35.04 Available to promise
```

### Related end-to-end journeys

- [50 · Forecast to plan](../V2/50-Forecast-to-plan.md)
- [70 · Plan to produce](../V2/70-Plan-to-produce.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M35.01 · Demand forecasts](Demand-forecasts.md) | Demand planner → Sales lead | Select historical demand | Publish dated forecast |
| [UC-M35.02 · Sales and operations planning](Sales-and-operations-planning.md) | Supply planner → Operations director | Consume forecast with firm orders | Agree constrained plan |
| [UC-M35.03 · Safety stock and sourcing](Safety-stock-and-sourcing.md) | Supply planner → Inventory manager | Review lead times | Publish policy |
| [UC-M35.04 · Available to promise](Available-to-promise.md) | Order planner → Sales manager | Check free units | Reserve capacity |
