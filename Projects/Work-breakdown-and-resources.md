<!-- LK ERP submodule design -->
# M28.02 · Work breakdown and resources

[Projects overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Project planner** — Break project into tasks and maintain the supporting records in `resource_booking`, `task_dependency`.
- **Review** — Project manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Milestone slippage and resource utilization. Filter by permitted organization, status and date. Drill through to `project_task` and its source evidence.

## Workflow

1. Break project into tasks.
2. Sequence milestones.
3. Book team.
4. Update progress.

**Business rule** — Reject cyclic parents and overbooking across projects. Task dates outside the baseline need approval.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M28.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Project planner"]) --> S0["Break project into tasks"]
    S0 --> S1["Sequence milestones"]
    S1 --> S2["Book team"]
    S2 --> S3["Update progress"]
    S3 --> R(["Review outcome M28.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `projects.project_task`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Project planner, Project manager | Only assigned records and permitted fields |
| `.create`, `.update` | Project planner | New or returned drafts only. System events remain append-only |
| `.submit` | Project planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Project manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Projects service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Project manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Project manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `project_task`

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
| `project_id` | uuid | Required | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `parent_id` | uuid | Optional | FK → `project_task` |
| `planned_from` | date | Required | Planned from |
| `planned_to` | date | Required | Planned to |
| `progress` | decimal(20,10) | Required | Progress |

### `resource_booking`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_task_id, line_no)`.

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
| `project_task_id` | uuid | Required | FK → `project_task` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `work_date` | date | Required | Work date |
| `hours` | decimal(20,6) | Required | Hours |
| `cost_rate` | decimal(20,4) | Required | Cost rate |

### `task_dependency`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_task_id, line_no)`.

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
| `project_task_id` | uuid | Required | FK → `project_task` |
| `line_no` | integer | Required | Stable sequence within parent |
| `predecessor_id` | uuid | Required | FK → `project_task` |
| `relation_kind` | text | Required | Relation kind |
| `lag_days` | integer | Required | Lag days |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md)
- **Used by** — [Projects · Timesheets and costs](../Projects/Timesheets-and-costs.md)
- **M28.02-A** — Run the workflow through “Update progress”. Confirm the outcome in the milestone slippage and resource utilization report and inspect the actor, timestamp and source revision.
- **M28.02-B** — Reject cyclic parents and overbooking across projects. Task dates outside the baseline need approval. Verify the affected records and audit trail after this case.
- **M28.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `projects.project_task.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md)
