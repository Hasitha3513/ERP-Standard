<!-- LK ERP submodule design -->
# M22.06 · Physical counts

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Count officer** — Freeze snapshot and maintain the supporting records in `count_line`, `recount`.
- **Review** — Stock controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Count accuracy and adjustment value. Filter by permitted organization, status and date. Drill through to `stock_count` and its source evidence.

## Workflow

1. Freeze snapshot.
2. Assign blind counts.
3. Reconcile intervening moves.
4. Recount.
5. Post variance.

**Business rule** — Hide expected quantity from blind counters. Zero counted is distinct from an uncounted line.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M22.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Count officer"]) --> S0["Freeze snapshot"]
    S0 --> S1["Assign blind counts"]
    S1 --> S2["Reconcile intervening moves"]
    S2 --> S3["Recount"]
    S3 --> S4["Post variance"]
    S4 --> R(["Review outcome M22.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.stock_count`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Count officer, Stock controller | Only assigned records and permitted fields |
| `.create`, `.update` | Count officer | New or returned drafts only. System events remain append-only |
| `.submit` | Count officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Stock controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Stock controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Stock controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

The counting interface excludes expected quantities and cost fields. Only the independent reviewer can compare against the snapshot.

## Database tables and fields


### `stock_count`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, count_no)`.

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
| `count_no` | text | Required | Count no |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `snapshot_at` | timestamptz | Required | Snapshot at |
| `blind` | boolean | Required | Blind |

### `count_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stock_count_id, line_no)`.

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
| `stock_count_id` | uuid | Required | FK → `stock_count` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bin_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `expected` | decimal(20,6) | Required | Expected |
| `counted` | decimal(20,6) | Optional | Counted |
| `reason` | text | Optional | Reason |
| `adjustment_id` | uuid | Optional | FK → [stock_move](../Inventory/Stock-ledger.md) |

### `recount`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stock_count_id, line_no)`.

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
| `stock_count_id` | uuid | Required | FK → `stock_count` |
| `line_no` | integer | Required | Stable sequence within parent |
| `count_line_id` | uuid | Required | FK → `count_line` |
| `counter_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `counted` | decimal(20,6) | Required | Counted |
| `occurred_at` | timestamptz | Required | Occurred at |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md)
- **M22.06-A** — Run the workflow through “Post variance”. Confirm the outcome in the count accuracy and adjustment value report and inspect the actor, timestamp and source revision.
- **M22.06-B** — Hide expected quantity from blind counters. Zero counted is distinct from an uncounted line. Verify the affected records and audit trail after this case.
- **M22.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.stock_count.approve`. Expect no disclosed record, no business update and a logged denial.
