<!-- LK ERP submodule design -->
# M03.04 · Products and variants

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Product steward** — Select tracking policy and maintain the supporting records in `variant`.
- **Review** — Inventory manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — SKU and tracking catalogue. Filter by permitted organization, status and date. Drill through to `product` and its source evidence.

## Workflow

1. Select tracking policy.
2. Define variants.
3. Validate scan codes.
4. Release SKU.

**Business rule** — Require one default variant for a simple product. Enforce unique SKU and nonempty barcode per tenant.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Product steward"]) --> S0["Select tracking policy"]
    S0 --> S1["Define variants"]
    S1 --> S2["Validate scan codes"]
    S2 --> S3["Release SKU"]
    S3 --> R(["Review outcome M03.04-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `master_data.product`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Product steward, Inventory manager | Only assigned records and permitted fields |
| `.create`, `.update` | Product steward | New or returned drafts only. System events remain append-only |
| `.submit` | Product steward | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Inventory manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Inventory manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Inventory manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `product`

Primary key `(tenant_id, id)`. Unique `(tenant_id, item_code)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `item_code` | text | Required | Item code |
| `name` | text | Required | Name |
| `category` | text | Required | Category |
| `base_unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `tracking_mode` | text | Required | Tracking mode |

### `variant`

Primary key `(tenant_id, id)`. Unique `(tenant_id, product_id, line_no)`. Also enforce uniqueness on `tenant_id, product_id, sku`. Also enforce unique tenant SKU, unique nonblank barcode and one default variant per product.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `product_id` | uuid | Required | FK → `product` |
| `line_no` | integer | Required | Stable sequence within parent |
| `sku` | text | Required | Sku |
| `barcode` | text | Optional | Barcode |
| `attributes` | jsonb | Required | Attributes |
| `active` | boolean | Required | Active |
| `is_default` | boolean | Required | Is default |

## Dependencies and acceptance checks

- **References** — [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md), [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md), [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md), [Trade · Customs and duties](../Trade/Customs-and-duties.md), [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Manufacturing · Demand and MRP](../Manufacturing/Demand-and-MRP.md), [POS · Scanning and checkout](../POS/Scanning-and-checkout.md), [Master-Data · Pricing and currencies](../Master-Data/Pricing-and-currencies.md), [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md), [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md), [Inventory · Replenishment](../Inventory/Replenishment.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md), [Inventory · Reservations](../Inventory/Reservations.md), [Sales · Sales agreements](../Sales/Sales-agreements.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md), [Service · Contracts and warranty](../Service/Contracts-and-warranty.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md), [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md), [Inventory · Physical counts](../Inventory/Physical-counts.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md), [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **M03.04-A** — Run the workflow through “Release SKU”. Confirm the outcome in the sku and tracking catalogue report and inspect the actor, timestamp and source revision.
- **M03.04-B** — Require one default variant for a simple product. Enforce unique SKU and nonempty barcode per tenant. Verify the affected records and audit trail after this case.
- **M03.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.product.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) · [Inventory · Kits and bundles](../Inventory/Kits-and-bundles.md) · [Planning · Demand forecasts](../Planning/Demand-forecasts.md) · [Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) · [Planning · Sales and operations planning](../Planning/Sales-and-operations-planning.md) · [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) · [Product-Lifecycle · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md)
