# I03 · Logistics

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Consignment freight

**Decision to resolve** — Does every leg fit the booked vehicle?

Dispatcher → Transport manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I03.01 · Waybill](01-Waybill.md) | Validate consignment and promised window | [M24.03 · Routes and stops](../../Transport/Routes-and-stops.md) · [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) |
| [I03.02 · Load consolidation](02-Load-consolidation.md) | Calculate load after every stop | [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) · [M24.10 · Freight planning and route capacity](../../Transport/Freight-planning-and-route-capacity.md) |
| [I03.03 · Carrier settlement](03-Carrier-settlement.md) | Allocate shared carrier charges | [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) · [M24.08 · Carrier freight](../../Transport/Carrier-freight.md) |

**Additional workflow** — [Waiting-time dispute](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Waybill**, **Load consolidation** and **Carrier settlement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Peak utilization, undelivered packages. Start with [On-time consignments](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Split the pickup and preserve the unassigned balance on its original waybill.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Transport](../../Transport/README.md) · [Maintenance](../../Maintenance/README.md) · [Service](../../Service/README.md) · [Accounts](../../Accounts/README.md)

### Additional requirements

Consignments, waybills, rate cards, carrier settlements and waiting charges.

### Pilot workflow

Book freight → consolidate → dispatch → obtain proof → bill → settle carrier.

### Acceptance test

Two consignments share one trip. Allocate cost once and reconcile total trip margin.
