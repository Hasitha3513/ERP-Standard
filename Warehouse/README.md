# M23 · Warehouse execution

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Warehouse supervisor / picker

**Practical example** — [Short picks](Field-Guide.md)

## Functional scope

Zones, bins, handling units, put-away, replenishment, waves, packing, staging and cycle counts.

## Main workflow

Unload → scan → put away → pick → pack → stage → hand over.

## Data and interfaces

- Key business fields include bin, handling unit, task, operator, scan, quantity, lot.
- Coordinate with [Inventory](../Inventory/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Pick accuracy, bin utilization, pending tasks.

## Acceptance scenario M23-01

Picking a quarantined lot fails. A bin move leaves total site quantity unchanged.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M23.01 | [Sites zones and bins](Sites-zones-and-bins.md) | `warehouse`, `bin` | Warehouse planner → Warehouse manager |
| M23.02 | [Handling units and putaway](Handling-units-and-putaway.md) | `handling_unit`, `putaway_task` | Warehouse operator → Warehouse supervisor |
| M23.03 | [Bin replenishment](Bin-replenishment.md) | `bin_transfer`, `bin_move` | Warehouse operator → Warehouse supervisor |
| M23.04 | [Picking waves](Picking-waves.md) | `pick_wave`, `pick_task` | Picker → Warehouse supervisor |
| M23.05 | [Packing and staging](Packing-and-staging.md) | `package`, `package_content` | Packer → Dispatch supervisor |
| M23.06 | [Cycle counts](Cycle-counts.md) | `cycle_plan`, `cycle_task` | Count planner → Warehouse supervisor |
| M23.07 | [Cross docking](Cross-docking.md) | `cross_dock`, `dock_link` | Dock planner → Warehouse supervisor |
