<!-- LK ERP submodule design -->
# M26.04 · Work orders and consumption

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Production planner** — Release job and maintain the supporting records in `production_input`, `operation_result`.
- **Review** — Production supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Job status and material variance. Filter by permitted organization, status and date. Drill through to `production_order` and its source evidence.

## Workflow

1. Release job.
2. Reserve components.
3. Confirm issues.
4. Record operations.
5. Return unused inputs.

**Business rule** — Require authorized substitutions. Sum of job issues less returns must reconcile to stock and work in progress.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production planner"]) --> S0["Release job"]
    S0 --> S1["Reserve components"]
    S1 --> S2["Confirm issues"]
    S2 --> S3["Record operations"]
    S3 --> S4["Return unused inputs"]
    S4 --> R(["Review outcome M26.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.production_order`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Production planner, Production supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Production planner | New or returned drafts only. System events remain append-only |
| `.submit` | Production planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Production supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Production supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Production supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `production_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, job_no)`.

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
| `job_no` | text | Required | Job no |
| `bom_id` | uuid | Required | FK → [bom](../Manufacturing/Bills-of-materials.md) |
| `planned` | decimal(20,6) | Required | Planned |
| `scheduled_on` | date | Required | Scheduled on |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |

### `production_input`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, production_order_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, production_order_id, stock_line_id`.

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
| `production_order_id` | uuid | Required | FK → `production_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `stock_line_id` | uuid | Required | FK → [stock_line](../Inventory/Stock-ledger.md) |
| `routing_step_id` | uuid | Required | FK → [routing_step](../Manufacturing/Routing-and-capacity.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `issued_at` | timestamptz | Required | Issued at |
| `operator_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `operation_result`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, production_order_id, line_no)`.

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
| `production_order_id` | uuid | Required | FK → `production_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `routing_step_id` | uuid | Required | FK → [routing_step](../Manufacturing/Routing-and-capacity.md) |
| `operator_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Optional | Ends at |
| `good` | decimal(20,6) | Required | Good |
| `rejected` | decimal(20,6) | Required | Rejected |

## Dependencies and acceptance checks

- **References** — [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md), [Identity · Memberships](../Identity/Memberships.md), [Inventory · Stock ledger](../Inventory/Stock-ledger.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md), [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md)
- **Used by** — [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md), [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md), [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md)
- **M26.04-A** — Run the workflow through “Return unused inputs”. Confirm the outcome in the job status and material variance report and inspect the actor, timestamp and source revision.
- **M26.04-B** — Require authorized substitutions. Sum of job issues less returns must reconcile to stock and work in progress. Verify the affected records and audit trail after this case.
- **M26.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.production_order.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Manufacturing · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md)
