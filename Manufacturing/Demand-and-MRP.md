<!-- LK ERP submodule design -->
# M26.01 · Demand and MRP

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Production planner** — Combine forecasts and firm orders and maintain the supporting records in `mrp_need`.
- **Review** — Planning manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Material shortages by date. Filter by permitted organization, status and date. Drill through to `mrp_run` and its source evidence.

## Workflow

1. Combine forecasts and firm orders.
2. Explode material demand.
3. Net available supply.
4. Suggest purchase or production.

**Business rule** — Avoid double counting consumed forecast. Demand 20 with 12 free and no inbound yields a shortage of 8.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production planner"]) --> S0["Combine forecasts and firm orders"]
    S0 --> S1["Explode material demand"]
    S1 --> S2["Net available supply"]
    S2 --> D{"Buy from supplier?"}
    D -->|Yes| Y(["Suggest purchase"])
    D -->|No| N(["Suggest production"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.mrp_run`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Production planner, Planning manager | Only assigned records and permitted fields |
| `.create`, `.update` | Production planner | New or returned drafts only. System events remain append-only |
| `.submit` | Production planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Planning manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Planning manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Planning manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `mrp_run`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, run_no)`.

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
| `run_no` | text | Required | Run no |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `horizon_start` | date | Required | Horizon start |
| `horizon_end` | date | Required | Horizon end |
| `snapshot_at` | timestamptz | Required | Snapshot at |

### `mrp_need`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, mrp_run_id, line_no)`.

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
| `mrp_run_id` | uuid | Required | FK → `mrp_run` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `required_on` | date | Required | Required on |
| `gross` | decimal(20,6) | Required | Gross |
| `free` | decimal(20,6) | Required | Free |
| `inbound` | decimal(20,6) | Required | Inbound |
| `net` | decimal(20,6) | Required | Net |
| `supply_type` | text | Required | Supply type |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — No additional direct record links.
- **M26.01-A** — Run the workflow through “Suggest purchase or production”. Confirm the outcome in the material shortages by date report and inspect the actor, timestamp and source revision.
- **M26.01-B** — Avoid double counting consumed forecast. Demand 20 with 12 free and no inbound yields a shortage of 8. Verify the affected records and audit trail after this case.
- **M26.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.mrp_run.approve`. Expect no disclosed record, no business update and a logged denial.

## Handoff control

Consume the approved forecast version once for each period, site and SKU. Add firm orders only to the extent they were excluded from that forecast. Show independent project demand separately.

See [M35.02 · Sales and operations planning](../Planning/Sales-and-operations-planning.md).
