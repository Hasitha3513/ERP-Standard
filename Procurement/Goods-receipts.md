<!-- LK ERP submodule design -->
# M21.06 · Goods receipts

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Receiving officer** — Scan delivery and maintain the supporting records in `grn_line`.
- **Review** — Warehouse supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Receipt discrepancies and supplier lead time. Filter by permitted organization, status and date. Drill through to `goods_receipt` and its source evidence.

## Workflow

1. Scan delivery.
2. Count quantities.
3. Inspect goods.
4. Post accepted stock.
5. Track shortages.

**Business rule** — Accepted plus rejected must equal inspected quantity at completion. Do not post stock for refused goods.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Receiving officer"]) --> S0["Scan delivery"]
    S0 --> S1["Count quantities"]
    S1 --> S2["Inspect goods"]
    S2 --> S3["Post accepted stock"]
    S3 --> S4["Track shortages"]
    S4 --> R(["Review outcome M21.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.goods_receipt`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Receiving officer, Warehouse supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Receiving officer | New or returned drafts only. System events remain append-only |
| `.submit` | Receiving officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Warehouse supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Warehouse supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Warehouse supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `goods_receipt`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, grn_no)`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `grn_no` | text | Required | Grn no |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `received_at` | timestamptz | Required | Received at |
| `supplier_note` | text | Required | Supplier note |

### `grn_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, goods_receipt_id, line_no)`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `goods_receipt_id` | uuid | Required | FK → `goods_receipt` |
| `line_no` | integer | Required | Stable sequence within parent |
| `po_line_id` | uuid | Required | FK → [po_line](../Procurement/Purchase-orders.md) |
| `received` | decimal(20,6) | Required | Received |
| `accepted` | decimal(20,6) | Required | Accepted |
| `rejected` | decimal(20,6) | Required | Rejected |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Trade · Landed costs](../Trade/Landed-costs.md), [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md), [Procurement · Supplier returns](../Procurement/Supplier-returns.md)
- **M21.06-A** — Run the workflow through “Track shortages”. Confirm the outcome in the receipt discrepancies and supplier lead time report and inspect the actor, timestamp and source revision.
- **M21.06-B** — Accepted plus rejected must equal inspected quantity at completion. Do not post stock for refused goods. Verify the affected records and audit trail after this case.
- **M21.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.goods_receipt.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Warehouse · Cross docking](../Warehouse/Cross-docking.md)
