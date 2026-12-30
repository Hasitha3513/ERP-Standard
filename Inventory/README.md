# M22 · Stock and valuation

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
