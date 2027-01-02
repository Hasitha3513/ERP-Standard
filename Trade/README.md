# M30 · Imports and exports

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Trade))
    M30.01 Shipments and tracking
    M30.02 Letters of credit and insurance
    M30.03 Customs and duties
    M30.04 Landed costs
    M30.05 Document discrepancies
```

### Related end-to-end journeys

- [X3 · Import to landed cost](../V2/X3-Import-to-landed-cost.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M30.01 · Shipments and tracking](Shipments-and-tracking.md) | Trade coordinator → Trade manager | Book shipment | Close file |
| [UC-M30.02 · Letters of credit and insurance](Letters-of-credit-and-insurance.md) | Trade finance officer → Treasurer | Arrange cover or bank facility | Settle or renew |
| [UC-M30.03 · Customs and duties](Customs-and-duties.md) | Trade coordinator → Trade reviewer | Collect commercial evidence | Confirm clearance |
| [UC-M30.04 · Landed costs](Landed-costs.md) | Cost accountant → Controller | Collect eligible charges | Post adjustment |
| [UC-M30.05 · Document discrepancies](Document-discrepancies.md) | Trade officer → Trade manager | Compare packing list, invoice and shipment evidence | Record clearance decision |
