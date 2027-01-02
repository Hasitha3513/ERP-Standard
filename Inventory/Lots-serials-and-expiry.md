<!-- LK ERP submodule design -->
# M22.01 · Lots serials and expiry

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Stock controller** — Identify tracking type and maintain the supporting records in `serial`.
- **Review** — Quality manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Expiry buckets and batch genealogy. Filter by permitted organization, status and date. Drill through to `lot` and its source evidence.

## Workflow

1. Identify tracking type.
2. Register batch.
3. Assign serials.
4. Inspect.
5. Release eligible stock.

**Business rule** — Serial must be unique per SKU. Expiry cannot precede manufacture. Block expired or recalled units.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M22.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Stock controller"]) --> S0["Identify tracking type"]
    S0 --> S1["Register batch"]
    S1 --> S2["Assign serials"]
    S2 --> S3["Inspect"]
    S3 --> S4["Release eligible stock"]
    S4 --> R(["Review outcome M22.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.lot`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Stock controller, Quality manager | Only assigned records and permitted fields |
| `.create`, `.update` | Stock controller | New or returned drafts only. System events remain append-only |
| `.submit` | Stock controller | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Quality manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Quality manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Quality manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `lot`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, variant_id, lot_no)`.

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
| `lot_no` | text | Required | Lot no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `manufactured` | date | Optional | Manufactured |
| `expires` | date | Optional | Expires |
| `supplier_lot` | text | Optional | Supplier lot |
| `quality_state` | text | Required | Quality state |

### `serial`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lot_id, line_no)`. Also enforce unique serial_code per tenant, company and variant. Match the lot’s variant.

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
| `lot_id` | uuid | Required | FK → `lot` |
| `line_no` | integer | Required | Stable sequence within parent |
| `serial_code` | text | Required | Serial code |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `warranty_end` | date | Optional | Warranty end |
| `current_location` | text | Optional | Current location |
| `disposition` | text | Required | Disposition |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md)
- **Used by** — [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md), [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Quality · Inspections](../Quality/Inspections.md), [Warehouse · Picking waves](../Warehouse/Picking-waves.md), [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md), [Quality · Lot recalls](../Quality/Lot-recalls.md), [Inventory · Reservations](../Inventory/Reservations.md), [Service · Contracts and warranty](../Service/Contracts-and-warranty.md), [Inventory · Physical counts](../Inventory/Physical-counts.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md)
- **M22.01-A** — Run the workflow through “Release eligible stock”. Confirm the outcome in the expiry buckets and batch genealogy report and inspect the actor, timestamp and source revision.
- **M22.01-B** — Serial must be unique per SKU. Expiry cannot precede manufacture. Block expired or recalled units. Verify the affected records and audit trail after this case.
- **M22.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.lot.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) · [Rentals · Rental pool and rates](../Rentals/Rental-pool-and-rates.md)
