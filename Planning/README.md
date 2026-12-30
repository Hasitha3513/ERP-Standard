# M35 · Demand and supply planning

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
