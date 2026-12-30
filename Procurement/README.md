# M21 · Purchasing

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
