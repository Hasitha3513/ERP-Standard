<!-- LK ERP submodule design -->
# M23.06 · Cycle counts

[Warehouse overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Count planner** — Rank bins and maintain the supporting records in `cycle_task`.
- **Review** — Warehouse supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Cycle count coverage. Filter by permitted organization, status and date. Drill through to `cycle_plan` and its source evidence.

## Workflow

1. Rank bins.
2. Schedule repeat counts.
3. Assign counter.
4. Verify completion.
5. Reset due date.

**Business rule** — A missed task remains overdue until the corresponding stock count is authorized.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M23.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Count planner"]) --> S0["Rank bins"]
    S0 --> S1["Schedule repeat counts"]
    S1 --> S2["Assign counter"]
    S2 --> S3["Verify completion"]
    S3 --> S4["Reset due date"]
    S4 --> R(["Review outcome M23.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `warehouse.cycle_plan`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Count planner, Warehouse supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Count planner | New or returned drafts only. System events remain append-only |
| `.submit` | Count planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Warehouse supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Warehouse service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Warehouse supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Warehouse supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cycle_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_code)`.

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
| `plan_code` | text | Required | Plan code |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `abc_class` | text | Required | Abc class |
| `frequency_days` | integer | Required | Frequency days |

### `cycle_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cycle_plan_id, line_no)`.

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
| `cycle_plan_id` | uuid | Required | FK → `cycle_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `bin_id` | uuid | Required | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `next_due` | date | Required | Next due |
| `counter_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `stock_count_id` | uuid | Optional | FK → [stock_count](../Inventory/Physical-counts.md) |
| `last_completed` | date | Optional | Last completed |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Inventory · Physical counts](../Inventory/Physical-counts.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — No additional direct record links.
- **M23.06-A** — Run the workflow through “Reset due date”. Confirm the outcome in the cycle count coverage report and inspect the actor, timestamp and source revision.
- **M23.06-B** — A missed task remains overdue until the corresponding stock count is authorized. Verify the affected records and audit trail after this case.
- **M23.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `warehouse.cycle_plan.approve`. Expect no disclosed record, no business update and a logged denial.
