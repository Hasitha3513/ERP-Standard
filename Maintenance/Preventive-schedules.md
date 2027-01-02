<!-- LK ERP submodule design -->
# M25.02 · Preventive schedules

[Maintenance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Maintenance planner** — Define time or usage interval and maintain the supporting records in `service_trigger`.
- **Review** — Maintenance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Overdue service and next due date. Filter by permitted organization, status and date. Drill through to `service_plan` and its source evidence.

## Workflow

1. Define time or usage interval.
2. Evaluate earliest trigger.
3. Generate job.
4. Reset on verified service.

**Business rule** — Time and usage thresholds reached together must produce one open job for that service window.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M25.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Maintenance planner"]) --> S0["Define time or usage interval"]
    S0 --> S1["Evaluate earliest trigger"]
    S1 --> S2["Generate job"]
    S2 --> S3["Reset on verified service"]
    S3 --> R(["Review outcome M25.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `maintenance.service_plan`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Maintenance planner, Maintenance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Maintenance planner | New or returned drafts only. System events remain append-only |
| `.submit` | Maintenance planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Maintenance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Maintenance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Maintenance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Maintenance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `service_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `equipment_id` | uuid | Required | FK → [equipment](../Maintenance/Equipment-meters.md) |
| `interval_days` | integer | Optional | Interval days |
| `interval_units` | decimal(20,6) | Optional | Interval units |
| `blocking` | boolean | Required | Blocking |

### `service_trigger`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, service_plan_id, line_no)`.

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
| `service_plan_id` | uuid | Required | FK → `service_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due_on` | date | Optional | Due on |
| `due_reading` | decimal(20,6) | Optional | Due reading |
| `triggered_at` | timestamptz | Optional | Triggered at |
| `work_ref` | text | Optional | Work ref |

## Dependencies and acceptance checks

- **References** — [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md)
- **Used by** — No additional direct record links.
- **M25.02-A** — Run the workflow through “Reset on verified service”. Confirm the outcome in the overdue service and next due date report and inspect the actor, timestamp and source revision.
- **M25.02-B** — Time and usage thresholds reached together must produce one open job for that service window. Verify the affected records and audit trail after this case.
- **M25.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `maintenance.service_plan.approve`. Expect no disclosed record, no business update and a logged denial.
