<!-- LK ERP submodule design -->
# M23.02 · Handling units and putaway

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Warehouse operator** — Scan incoming unit and maintain the supporting records in `putaway_task`.
- **Review** — Warehouse supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unstored receipts and putaway time. Filter by permitted organization, status and date. Drill through to `handling_unit` and its source evidence.

## Workflow

1. Scan incoming unit.
2. Verify contents.
3. Recommend bin.
4. Confirm destination scan.

**Business rule** — Reject blocked or incompatible bins and prevent simultaneous over-allocation of remaining capacity.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Warehouse operator"]) --> S0["Scan incoming unit"]
    S0 --> S1["Verify contents"]
    S1 --> S2["Recommend bin"]
    S2 --> S3["Confirm destination scan"]
    S3 --> R(["Review outcome M23.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.handling_unit`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Warehouse operator, Warehouse supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Warehouse operator | New or returned drafts only. System events remain append-only |
| `.submit` | Warehouse operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Warehouse supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Warehouse service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Warehouse supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Warehouse supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `handling_unit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, label_no)`.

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
| `label_no` | text | Required | Label no |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `goods_receipt_id` | uuid | Optional | FK → [goods_receipt](../Procurement/Goods-receipts.md) |
| `weight` | decimal(20,6) | Required | Weight |
| `volume` | decimal(20,6) | Required | Volume |

### `putaway_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, handling_unit_id, line_no)`.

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
| `handling_unit_id` | uuid | Required | FK → `handling_unit` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `target_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `operator_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `confirmed_at` | timestamptz | Optional | Confirmed at |

## Dependencies and acceptance checks

- **References** — [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md)
- **M23.02-A** — Run the workflow through “Confirm destination scan”. Confirm the outcome in the unstored receipts and putaway time report and inspect the actor, timestamp and source revision.
- **M23.02-B** — Reject blocked or incompatible bins and prevent simultaneous over-allocation of remaining capacity. Verify the affected records and audit trail after this case.
- **M23.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.handling_unit.approve`. Expect no disclosed record, no business update and a logged denial.
