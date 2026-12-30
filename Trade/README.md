# M30 · Imports and exports

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Trade coordinator / cost accountant

**Practical example** — [Freight allocation](Field-Guide.md)

## Functional scope

Shipment milestones, currencies, letters of credit, customs documents, insurance, duties and freight allocation.

## Main workflow

Book → document → clear → receive → allocate costs → reconcile.

## Data and interfaces

- Key business fields include shipment, entry reference, currency, charge, allocation driver, receipt.
- Coordinate with [Procurement](../Procurement/README.md), [Inventory](../Inventory/README.md), [Treasury](../Treasury/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Landed cost by shipment, document gaps, open commitments.

## Acceptance scenario M30-01

Allocated charges including rounding residual equal the source charge exactly.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M30.01 | [Shipments and tracking](Shipments-and-tracking.md) | `shipment`, `shipment_milestone`, `shipment_item` | Trade coordinator → Trade manager |
| M30.02 | [Letters of credit and insurance](Letters-of-credit-and-insurance.md) | `trade_facility`, `trade_condition` | Trade finance officer → Treasurer |
| M30.03 | [Customs and duties](Customs-and-duties.md) | `customs_entry`, `declaration_line` | Trade coordinator → Trade reviewer |
| M30.04 | [Landed costs](Landed-costs.md) | `landed_charge`, `landed_allocation` | Cost accountant → Controller |
| M30.05 | [Document discrepancies](Document-discrepancies.md) | `trade_discrepancy`, `document_check` | Trade officer → Trade manager |
