# M22 · Stock and valuation

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Stock controller / cost accountant

**Practical example** — [Availability](Field-Guide.md)

## Functional scope

Reservations, receipts, issues, transfers, lot and serial tracking, expiry, landed costs, costing and counts.

## Main workflow

Receive → inspect → release → reserve → issue or transfer → reconcile.

## Data and interfaces

- Key business fields include item, site, stock status, lot or serial, base quantity, cost layer, source.
- Coordinate with [Master-Data](../Master-Data/README.md), [Accounts](../Accounts/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Stock card, available stock, valuation, ageing, traceability.

## Acceptance scenario M22-01

With 10 usable units and 7 reserved, a competing reservation of 4 fails under strict allocation.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M22.01 | [Lots serials and expiry](Lots-serials-and-expiry.md) | `lot`, `serial` | Stock controller → Quality manager |
| M22.02 | [Stock ledger](Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` | Stock clerk → Stock controller |
| M22.03 | [Reservations](Reservations.md) | `reservation`, `reserved_stock` | Allocation clerk → Stock controller |
| M22.04 | [Transfers and transit](Transfers-and-transit.md) | `stock_transfer`, `transfer_line` | Stock clerk → Stock controller |
| M22.05 | [Costing and valuation](Costing-and-valuation.md) | `cost_layer`, `cost_consumption` | Cost accountant → Controller |
| M22.06 | [Physical counts](Physical-counts.md) | `stock_count`, `count_line`, `recount` | Count officer → Stock controller |
| M22.07 | [Replenishment](Replenishment.md) | `reorder_rule`, `supply_proposal` | Inventory planner → Inventory manager |
| M22.08 | [Consignment ownership](Consignment-ownership.md) | `consignment`, `consignment_line` | Stock controller → Cost accountant |
| M22.09 | [Kits and bundles](Kits-and-bundles.md) | `kit_definition`, `kit_component` | Product planner → Stock controller |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Inventory))
    M22.01 Lots serials and expiry
    M22.02 Stock ledger
    M22.03 Reservations
    M22.04 Transfers and transit
    M22.05 Costing and valuation
    M22.06 Physical counts
    M22.07 Replenishment
    M22.08 Consignment ownership
    M22.09 Kits and bundles
```

### Related end-to-end journeys

- [50 · Forecast to plan](../V2/50-Forecast-to-plan.md)
- [60 · Inventory to deliver](../V2/60-Inventory-to-deliver.md)
- [65 · Order to cash](../V2/65-Order-to-cash.md)
- [95 · Service to deliver](../V2/95-Service-to-deliver.md)
- [X1 · Offline checkout to till close](../V2/X1-Offline-checkout-to-till-close.md)
- [X3 · Import to landed cost](../V2/X3-Import-to-landed-cost.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M22.01 · Lots serials and expiry](Lots-serials-and-expiry.md) | Stock controller → Quality manager | Identify tracking type | Release eligible stock |
| [UC-M22.02 · Stock ledger](Stock-ledger.md) | Stock clerk → Stock controller | Validate receipt or issue | Update valuation |
| [UC-M22.03 · Reservations](Reservations.md) | Allocation clerk → Stock controller | Check usable stock | Consume or release hold |
| [UC-M22.04 · Transfers and transit](Transfers-and-transit.md) | Stock clerk → Stock controller | Request movement | Close |
| [UC-M22.05 · Costing and valuation](Costing-and-valuation.md) | Cost accountant → Controller | Select approved costing method | Reconcile ledger |
| [UC-M22.06 · Physical counts](Physical-counts.md) | Count officer → Stock controller | Freeze snapshot | Post variance |
| [UC-M22.07 · Replenishment](Replenishment.md) | Inventory planner → Inventory manager | Project available stock | Release supply request |
| [UC-M22.08 · Consignment ownership](Consignment-ownership.md) | Stock controller → Cost accountant | Register owner | Reconcile owner statement |
| [UC-M22.09 · Kits and bundles](Kits-and-bundles.md) | Product planner → Stock controller | Define sellable bundle | Process component returns |
