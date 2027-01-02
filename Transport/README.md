# M24 · Fleet and delivery

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Dispatcher / driver / fleet manager

**Practical example** — [Partial deliveries and cash](Field-Guide.md)

## Functional scope

Vehicles, hired carriers, routes, trips, fuel, proof of delivery, cash on delivery, freight bills and incidents.

## Main workflow

Plan → assign → load → dispatch → confirm stops → return → settle.

## Data and interfaces

- Key business fields include vehicle, driver, stops, load, manifest, odometer, POD, cash due.
- Coordinate with [Warehouse](../Warehouse/README.md), [Maintenance](../Maintenance/README.md), [Treasury](../Treasury/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Cost per km, failed stops, fuel efficiency, outstanding collections.

## Acceptance scenario M24-01

A partial delivery requires a disposition for undelivered goods before trip closure.

[Detailed operating plan](Trips.md)

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M24.01 | [Vehicle register](Vehicle-register.md) | `vehicle`, `vehicle_document` | Fleet officer → Fleet manager |
| M24.02 | [Driver qualifications](Driver-qualifications.md) | `driver`, `driver_class`, `driver_availability` | Fleet officer → Fleet manager |
| M24.03 | [Routes and stops](Routes-and-stops.md) | `route`, `route_stop` | Route planner → Dispatch supervisor |
| M24.04 | [Trips and load manifests](Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` | Dispatcher → Fleet manager |
| M24.05 | [Proof of delivery](Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` | Assigned driver → Dispatch supervisor |
| M24.06 | [Fuel and operating costs](Fuel-and-operating-costs.md) | `trip_log`, `trip_charge` | Assigned driver → Fleet manager |
| M24.07 | [Cash on delivery](Cash-on-delivery.md) | `cod_sheet`, `cod_event` | Assigned driver → Cash supervisor |
| M24.08 | [Carrier freight](Carrier-freight.md) | `freight_contract`, `freight_charge` | Transport officer → Fleet manager |
| M24.09 | [Accidents and claims](Accidents-and-claims.md) | `fleet_incident`, `insurance_claim` | Fleet officer → Safety manager |
| M24.10 | [Freight planning and route capacity](Freight-planning-and-route-capacity.md) | `load_plan`, `load_leg` | Route planner → Fleet manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Transport))
    M24.01 Vehicle register
    M24.02 Driver qualifications
    M24.03 Routes and stops
    M24.04 Trips and load manifests
    M24.05 Proof of delivery
    M24.06 Fuel and operating costs
    M24.07 Cash on delivery
    M24.08 Carrier freight
    M24.09 Accidents and claims
    M24.10 Freight planning and route capacity
```

### Related end-to-end journeys

- [60 · Inventory to deliver](../V2/60-Inventory-to-deliver.md)
- [65 · Order to cash](../V2/65-Order-to-cash.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M24.01 · Vehicle register](Vehicle-register.md) | Fleet officer → Fleet manager | Register owned or hired vehicle | Release to dispatch |
| [UC-M24.02 · Driver qualifications](Driver-qualifications.md) | Fleet officer → Fleet manager | Verify internal or contracted driver | Activate |
| [UC-M24.03 · Routes and stops](Routes-and-stops.md) | Route planner → Dispatch supervisor | Group destinations | Estimate distance and service time |
| [UC-M24.04 · Trips and load manifests](Trips-and-load-manifests.md) | Dispatcher → Fleet manager | Reserve available crew and vehicle | Reconcile trip |
| [UC-M24.05 · Proof of delivery](Proof-of-delivery.md) | Assigned driver → Dispatch supervisor | Confirm arrival | Route returns |
| [UC-M24.06 · Fuel and operating costs](Fuel-and-operating-costs.md) | Assigned driver → Fleet manager | Record starting meter | Review anomalies |
| [UC-M24.07 · Cash on delivery](Cash-on-delivery.md) | Assigned driver → Cash supervisor | Confirm collectible invoice | Investigate shortage |
| [UC-M24.08 · Carrier freight](Carrier-freight.md) | Transport officer → Fleet manager | Agree carrier rate | Release payable |
| [UC-M24.09 · Accidents and claims](Accidents-and-claims.md) | Fleet officer → Safety manager | Record incident | Confirm repair clearance |
| [UC-M24.10 · Freight planning and route capacity](Freight-planning-and-route-capacity.md) | Route planner → Fleet manager | Combine pickups and drop-offs | Publish trip |
