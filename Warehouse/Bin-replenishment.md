<!-- LK ERP submodule design -->
# M23.03 · Bin replenishment

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Warehouse operator** — Detect pick-face shortage and maintain the supporting records in `bin_move`.
- **Review** — Warehouse supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pick-face shortages and pending moves. Filter by permitted organization, status and date. Drill through to `bin_transfer` and its source evidence.

## Workflow

1. Detect pick-face shortage.
2. Reserve stock in storage bins.
3. Scan both bins.
4. Confirm quantity.

**Business rule** — Require different bins within the same warehouse. Bin movement cannot change site valuation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Warehouse operator"]) --> S0["Detect pick-face shortage"]
    S0 --> S1["Reserve stock in storage bins"]
    S1 --> S2["Scan both bins"]
    S2 --> S3["Confirm quantity"]
    S3 --> R(["Review outcome M23.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.bin_transfer`.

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


### `bin_transfer`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, task_no)`.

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
| `task_no` | text | Required | Task no |
| `origin_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `target_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `priority` | text | Required | Priority |
| `assigned_to_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `bin_move`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bin_transfer_id, line_no)`.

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
| `bin_transfer_id` | uuid | Required | FK → `bin_transfer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `planned` | decimal(20,6) | Required | Planned |
| `moved` | decimal(20,6) | Required | Moved |
| `confirmed_at` | timestamptz | Optional | Confirmed at |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — No additional direct record links.
- **M23.03-A** — Run the workflow through “Confirm quantity”. Confirm the outcome in the pick-face shortages and pending moves report and inspect the actor, timestamp and source revision.
- **M23.03-B** — Require different bins within the same warehouse. Bin movement cannot change site valuation. Verify the affected records and audit trail after this case.
- **M23.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.bin_transfer.approve`. Expect no disclosed record, no business update and a logged denial.
