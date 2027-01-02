<!-- LK ERP submodule design -->
# M28.03 · Timesheets and costs

[Projects overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Project employee** — Enter hours and maintain the supporting records in `project_time`.
- **Review** — Project manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Utilization and unbilled time. Filter by permitted organization, status and date. Drill through to `project_sheet` and its source evidence.

## Workflow

1. Enter hours.
2. Compare attendance.
3. Review chargeability.
4. Approve cost.
5. Mark billed hours.

**Business rule** — Reject overlapping billable allocations and prevent previously billed time from entering a new invoice.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M28.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Project employee"]) --> S0["Enter hours"]
    S0 --> S1["Compare attendance"]
    S1 --> S2["Review chargeability"]
    S2 --> S3["Approve cost"]
    S3 --> S4["Mark billed hours"]
    S4 --> R(["Review outcome M28.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `projects.project_sheet`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Project employee, Project manager | Only assigned records and permitted fields |
| `.create`, `.update` | Project employee | New or returned drafts only. System events remain append-only |
| `.submit` | Project employee | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Project manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Projects service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Project manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Project manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

An assigned employee can record only their own time. Project managers approve their project lines without access to unrelated projects.

## Database tables and fields


### `project_sheet`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sheet_no)`.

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
| `sheet_no` | text | Required | Sheet no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `week_start` | date | Required | Week start |

### `project_time`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_sheet_id, line_no)`.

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
| `project_sheet_id` | uuid | Required | FK → `project_sheet` |
| `line_no` | integer | Required | Stable sequence within parent |
| `project_task_id` | uuid | Required | FK → [project_task](../Projects/Work-breakdown-and-resources.md) |
| `work_date` | date | Required | Work date |
| `hours` | decimal(20,6) | Required | Hours |
| `billable` | boolean | Required | Billable |
| `rate` | decimal(20,4) | Required | Rate |
| `billed_ref` | text | Optional | Billed ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md)
- **Used by** — No additional direct record links.
- **M28.03-A** — Run the workflow through “Mark billed hours”. Confirm the outcome in the utilization and unbilled time report and inspect the actor, timestamp and source revision.
- **M28.03-B** — Reject overlapping billable allocations and prevent previously billed time from entering a new invoice. Verify the affected records and audit trail after this case.
- **M28.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `projects.project_sheet.approve`. Expect no disclosed record, no business update and a logged denial.
