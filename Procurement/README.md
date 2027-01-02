# M21 · Purchasing

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Requester / buyer / receiving officer

**Practical example** — [Three-way matching](Field-Guide.md)

## Functional scope

Requisitions, tenders, vendor comparisons, agreements, purchase orders, goods receipts, service acceptance, supplier bills and returns.

## Main workflow

Request → approve → compare bids → order → receive → match bill → release for payment.

## Data and interfaces

- Key business fields include supplier, request, PO line, accepted quantity, invoice reference, tolerance.
- Coordinate with [Budgeting](../Budgeting/README.md), [Inventory](../Inventory/README.md), [Accounts](../Accounts/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Open orders, purchase variance, supplier delivery performance.

## Acceptance scenario M21-01

Order 10, accept 8, bill 10. Hold unmatched 2 until resolution.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M21.01 | [Purchase requisitions](Purchase-requisitions.md) | `requisition`, `request_item` | Requester → Budget holder |
| M21.02 | [Supplier qualification](Supplier-qualification.md) | `supplier_profile`, `supplier_check` | Vendor officer → Procurement manager |
| M21.03 | [Tenders and bid evaluation](Tenders-and-bid-evaluation.md) | `tender`, `bid` | Buyer → Tender committee |
| M21.04 | [Purchase agreements](Purchase-agreements.md) | `purchase_agreement`, `purchase_rate` | Buyer → Procurement manager |
| M21.05 | [Purchase orders](Purchase-orders.md) | `purchase_order`, `po_line`, `order_revision` | Buyer → Procurement manager |
| M21.06 | [Goods receipts](Goods-receipts.md) | `goods_receipt`, `grn_line` | Receiving officer → Warehouse supervisor |
| M21.07 | [Service acceptance](Service-acceptance.md) | `service_receipt`, `accepted_service` | Service requester → Department head |
| M21.08 | [Supplier bills and matching](Supplier-bills-and-matching.md) | `supplier_bill`, `bill_line` | AP clerk → AP supervisor |
| M21.09 | [Supplier returns](Supplier-returns.md) | `supplier_return`, `vendor_return_item` | Receiving officer → Procurement manager |
| M21.10 | [Supplier performance](Supplier-performance.md) | `supplier_review`, `supplier_score` | Supplier analyst → Procurement manager |
| M21.11 | [Advance payments](Advance-payments.md) | `supplier_advance`, `advance_application` | AP officer → Payment releaser |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Procurement))
    M21.01 Purchase requisitions
    M21.02 Supplier qualification
    M21.03 Tenders and bid evaluation
    M21.04 Purchase agreements
    M21.05 Purchase orders
    M21.06 Goods receipts
    M21.07 Service acceptance
    M21.08 Supplier bills and matching
    M21.09 Supplier returns
    M21.10 Supplier performance
    M21.11 Advance payments
```

### Related end-to-end journeys

- [10 · Acquire to dispose](../V2/10-Acquire-to-dispose.md)
- [75 · Source to pay](../V2/75-Source-to-pay.md)
- [X3 · Import to landed cost](../V2/X3-Import-to-landed-cost.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M21.01 · Purchase requisitions](Purchase-requisitions.md) | Requester → Budget holder | Identify need | Release for sourcing |
| [UC-M21.02 · Supplier qualification](Supplier-qualification.md) | Vendor officer → Procurement manager | Register supplier | Reassess |
| [UC-M21.03 · Tenders and bid evaluation](Tenders-and-bid-evaluation.md) | Buyer → Tender committee | Issue RFQ | Award |
| [UC-M21.04 · Purchase agreements](Purchase-agreements.md) | Buyer → Procurement manager | Negotiate terms | Monitor expiry |
| [UC-M21.05 · Purchase orders](Purchase-orders.md) | Buyer → Procurement manager | Convert approved request | Track balance |
| [UC-M21.06 · Goods receipts](Goods-receipts.md) | Receiving officer → Warehouse supervisor | Scan delivery | Track shortages |
| [UC-M21.07 · Service acceptance](Service-acceptance.md) | Service requester → Department head | Confirm deliverables | Release for billing |
| [UC-M21.08 · Supplier bills and matching](Supplier-bills-and-matching.md) | AP clerk → AP supervisor | Capture supplier invoice | Post approved bill |
| [UC-M21.09 · Supplier returns](Supplier-returns.md) | Receiving officer → Procurement manager | Identify rejected goods | Match supplier credit or replacement |
| [UC-M21.10 · Supplier performance](Supplier-performance.md) | Supplier analyst → Procurement manager | Define receipt cohort | Agree corrective actions |
| [UC-M21.11 · Advance payments](Advance-payments.md) | AP officer → Payment releaser | Verify terms | Recover excess |
