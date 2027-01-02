# M18 · Order management

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Sales))
    M18.01 Quotations and discounts
    M18.02 Sales agreements
    M18.03 Credit control
    M18.04 Orders and backorders
    M18.05 Fulfilment and delivery
    M18.06 Customer invoicing
    M18.07 Returns and credit notes
    M18.08 Commissions and rebates
    M18.09 Direct shipment
```

### Related end-to-end journeys

- [65 · Order to cash](../V2/65-Order-to-cash.md)
- [80 · Project to profit](../V2/80-Project-to-profit.md)
- [85 · Prospect to quote](../V2/85-Prospect-to-quote.md)
- [95 · Service to deliver](../V2/95-Service-to-deliver.md)
- [X2 · Online checkout to settlement](../V2/X2-Online-checkout-to-settlement.md)
- [X5 · Agreement to recurring revenue](../V2/X5-Agreement-to-recurring-revenue.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M18.01 · Quotations and discounts](Quotations-and-discounts.md) | Sales representative → Sales manager | Select price list | Issue revision |
| [UC-M18.02 · Sales agreements](Sales-agreements.md) | Account executive → Sales manager | Negotiate terms | Renew or expire |
| [UC-M18.03 · Credit control](Credit-control.md) | Credit analyst → Credit controller | Calculate exposure | Approve limited override |
| [UC-M18.04 · Orders and backorders](Orders-and-backorders.md) | Order clerk → Sales manager | Confirm terms | Release fulfilment |
| [UC-M18.05 · Fulfilment and delivery](Fulfilment-and-delivery.md) | Dispatch clerk → Dispatch supervisor | Release pick | Resolve shortage |
| [UC-M18.06 · Customer invoicing](Customer-invoicing.md) | Billing clerk → Finance manager | Select billable sources | Open receivable |
| [UC-M18.07 · Returns and credit notes](Returns-and-credit-notes.md) | Returns officer → Credit controller | Authorize return | Apply or refund |
| [UC-M18.08 · Commissions and rebates](Commissions-and-rebates.md) | Sales analyst → Finance reviewer | Select eligible sale or collection | Reconcile payout |
| [UC-M18.09 · Direct shipment](Direct-shipment.md) | Order coordinator → Fulfilment manager | Link customer demand to supplier order | Match billing evidence |
