# M25 · Equipment maintenance

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Planner / technician

**Practical example** — [Service triggers](Field-Guide.md)

## Functional scope

Asset meters, preventive schedules, breakdowns, job cards, spare parts, warranties and downtime.

## Main workflow

Detect → prioritize → isolate equipment → repair → inspect → release.

## Data and interfaces

- Key business fields include equipment, meter, trigger, fault, work order, parts, labour.
- Coordinate with [Assets](../Assets/README.md), [Inventory](../Inventory/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Downtime, repair cost, overdue service, mean time to repair.

## Acceptance scenario M25-01

An unsafe vehicle under a blocking repair remains unavailable for dispatch.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M25.01 | [Equipment meters](Equipment-meters.md) | `equipment`, `meter_reading` | Technician → Maintenance supervisor |
| M25.02 | [Preventive schedules](Preventive-schedules.md) | `service_plan`, `service_trigger` | Maintenance planner → Maintenance manager |
| M25.03 | [Breakdowns and downtime](Breakdowns-and-downtime.md) | `breakdown`, `downtime` | Equipment operator → Maintenance supervisor |
| M25.04 | [Work orders and spares](Work-orders-and-spares.md) | `repair_order`, `repair_cost` | Technician → Maintenance supervisor |
| M25.05 | [Shutdown planning](Shutdown-planning.md) | `shutdown`, `shutdown_job` | Maintenance planner → Operations manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Maintenance))
    M25.01 Equipment meters
    M25.02 Preventive schedules
    M25.03 Breakdowns and downtime
    M25.04 Work orders and spares
    M25.05 Shutdown planning
```

### Related end-to-end journeys

- [10 · Acquire to dispose](../V2/10-Acquire-to-dispose.md)
- [93 · Rent to return](../V2/93-Rent-to-return.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M25.01 · Equipment meters](Equipment-meters.md) | Technician → Maintenance supervisor | Register equipment | Review abnormal changes |
| [UC-M25.02 · Preventive schedules](Preventive-schedules.md) | Maintenance planner → Maintenance manager | Define time or usage interval | Reset on verified service |
| [UC-M25.03 · Breakdowns and downtime](Breakdowns-and-downtime.md) | Equipment operator → Maintenance supervisor | Report failure | Confirm restoration |
| [UC-M25.04 · Work orders and spares](Work-orders-and-spares.md) | Technician → Maintenance supervisor | Assign job | Release equipment |
| [UC-M25.05 · Shutdown planning](Shutdown-planning.md) | Maintenance planner → Operations manager | Group jobs into downtime window | Obtain verified handback |
