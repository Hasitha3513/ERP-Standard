<!-- LK ERP submodule design -->
# M22.02 · Stock ledger

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Stock clerk** — Validate receipt or issue and maintain the supporting records in `stock_line`, `stock_cost`.
- **Review** — Stock controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Stock card and on-hand reconciliation. Filter by permitted organization, status and date. Drill through to `stock_move` and its source evidence.

## Workflow

1. Validate receipt or issue.
2. Convert unit.
3. Lock affected balance.
4. Append movement.
5. Update valuation.

**Business rule** — Track one unit per serialized line. Prevent negative usable balance unless a specific approved policy permits it.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M22.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Stock clerk"]) --> S0["Validate receipt or issue"]
    S0 --> S1["Convert unit"]
    S1 --> S2["Lock affected balance"]
    S2 --> S3["Append movement"]
    S3 --> S4["Update valuation"]
    S4 --> R(["Review outcome M22.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.stock_move`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Stock clerk, Stock controller | Only assigned records and permitted fields |
| `.create`, `.update` | Stock clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Stock clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Stock controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Stock controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Stock controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `stock_move`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, movement_no)`.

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
| `movement_no` | text | Required | Movement no |
| `kind` | text | Required | Kind |
| `source_ref` | text | Required | Source ref |
| `occurred_at` | timestamptz | Required | Occurred at |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |

### `stock_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stock_move_id, line_no)`.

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
| `stock_move_id` | uuid | Required | FK → `stock_move` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `serial_id` | uuid | Optional | FK → [serial](../Inventory/Lots-serials-and-expiry.md) |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `factor` | decimal(20,6) | Required | Factor |
| `signed_base_qty` | decimal(20,6) | Required | Signed base qty |
| `unit_cost` | decimal(20,4) | Required | Unit cost |
| `stock_status` | text | Required | Stock status |
| `consignment_id` | uuid | Optional | FK → [consignment](../Inventory/Consignment-ownership.md) |

### `stock_cost`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stock_move_id, line_no)`.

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
| `stock_move_id` | uuid | Required | FK → `stock_move` |
| `line_no` | integer | Required | Stable sequence within parent |
| `stock_line_id` | uuid | Required | FK → `stock_line` |
| `cost_category` | text | Required | Cost category |
| `amount` | decimal(20,4) | Required | Amount |
| `currency` | text | Required | Currency |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Inventory · Costing and valuation](../Inventory/Costing-and-valuation.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md), [Service · Parts and service billing](../Service/Parts-and-service-billing.md), [Inventory · Physical counts](../Inventory/Physical-counts.md)
- **M22.02-A** — Run the workflow through “Update valuation”. Confirm the outcome in the stock card and on-hand reconciliation report and inspect the actor, timestamp and source revision.
- **M22.02-B** — Track one unit per serialized line. Prevent negative usable balance unless a specific approved policy permits it. Verify the affected records and audit trail after this case.
- **M22.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.stock_move.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Keep custody, ownership and quality disposition separate. A supplier-owned unit on site counts in the physical reconciliation but must follow the consignment agreement before inclusion in owned valuation.

See [M22.08 · Consignment ownership](../Inventory/Consignment-ownership.md).
