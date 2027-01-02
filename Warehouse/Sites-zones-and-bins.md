<!-- LK ERP submodule design -->
# M23.01 · Sites zones and bins

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Warehouse planner** — Map physical layout and maintain the supporting records in `bin`.
- **Review** — Warehouse manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Space utilization by zone. Filter by permitted organization, status and date. Drill through to `warehouse` and its source evidence.

## Workflow

1. Map physical layout.
2. Define zones.
3. Label bins.
4. Validate capacities.
5. Activate.

**Business rule** — Enforce bin code uniqueness within site. Quarantine bins cannot supply normal picks.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Warehouse planner"]) --> S0["Map physical layout"]
    S0 --> S1["Define zones"]
    S1 --> S2["Label bins"]
    S2 --> S3["Validate capacities"]
    S3 --> S4["Activate"]
    S4 --> R(["Review outcome M23.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.warehouse`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Warehouse planner, Warehouse manager | Only assigned records and permitted fields |
| `.create`, `.update` | Warehouse planner | New or returned drafts only. System events remain append-only |
| `.submit` | Warehouse planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Warehouse manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Warehouse service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Warehouse manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Warehouse manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `warehouse`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, site_code)`.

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
| `site_code` | text | Required | Site code |
| `name` | text | Required | Name |
| `branch_id` | uuid | Required | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `location` | text | Required | Location |
| `timezone` | text | Required | Timezone |

### `bin`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, warehouse_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, warehouse_id, bin_code`.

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
| `warehouse_id` | uuid | Required | FK → `warehouse` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bin_code` | text | Required | Bin code |
| `zone` | text | Required | Zone |
| `purpose` | text | Required | Purpose |
| `capacity` | decimal(20,6) | Required | Capacity |
| `capacity_unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `blocked` | boolean | Required | Blocked |

## Dependencies and acceptance checks

- **References** — [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md), [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md), [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md), [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md), [Manufacturing · Demand and MRP](../Manufacturing/Demand-and-MRP.md), [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md), [Warehouse · Picking waves](../Warehouse/Picking-waves.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md), [Inventory · Replenishment](../Inventory/Replenishment.md), [Inventory · Reservations](../Inventory/Reservations.md), [Transport · Routes and stops](../Transport/Routes-and-stops.md), [Inventory · Physical counts](../Inventory/Physical-counts.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md)
- **M23.01-A** — Run the workflow through “Activate”. Confirm the outcome in the space utilization by zone report and inspect the actor, timestamp and source revision.
- **M23.01-B** — Enforce bin code uniqueness within site. Quarantine bins cannot supply normal picks. Verify the affected records and audit trail after this case.
- **M23.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.warehouse.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) · [Planning · Available to promise](../Planning/Available-to-promise.md) · [Planning · Demand forecasts](../Planning/Demand-forecasts.md) · [Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md)
