# M18 · Order management

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Sales officer / credit controller

**Practical example** — [Partial fulfilment](Field-Guide.md)

## Functional scope

Quotations, contracts, discounts, credit checks, orders, backorders, fulfilment, invoices, returns and credit notes.

## Main workflow

Quote → accept → check credit → reserve → dispatch → invoice → collect.

## Data and interfaces

- Key business fields include customer, quote revision, item, ordered, delivered, invoiced, terms.
- Coordinate with [Inventory](../Inventory/README.md), [Accounts](../Accounts/README.md), [Tax](../Tax/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Order book, fill rate, margins, overdue fulfilment.

## Acceptance scenario M18-01

Deliver 6 of 10 and keep 4 open. Reject a return of 7 against the 6 delivered.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M18.01 | [Quotations and discounts](Quotations-and-discounts.md) | `quotation`, `quote_line`, `quote_approval` | Sales representative → Sales manager |
| M18.02 | [Sales agreements](Sales-agreements.md) | `sales_agreement`, `agreement_line` | Account executive → Sales manager |
| M18.03 | [Credit control](Credit-control.md) | `credit_profile`, `credit_review` | Credit analyst → Credit controller |
| M18.04 | [Orders and backorders](Orders-and-backorders.md) | `sales_order`, `sales_line`, `order_address` | Order clerk → Sales manager |
| M18.05 | [Fulfilment and delivery](Fulfilment-and-delivery.md) | `fulfilment`, `fulfilment_line` | Dispatch clerk → Dispatch supervisor |
| M18.06 | [Customer invoicing](Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` | Billing clerk → Finance manager |
| M18.07 | [Returns and credit notes](Returns-and-credit-notes.md) | `sales_return`, `return_line`, `credit_note` | Returns officer → Credit controller |
| M18.08 | [Commissions and rebates](Commissions-and-rebates.md) | `incentive_plan`, `incentive_line` | Sales analyst → Finance reviewer |
| M18.09 | [Direct shipment](Direct-shipment.md) | `direct_order`, `direct_delivery` | Order coordinator → Fulfilment manager |
