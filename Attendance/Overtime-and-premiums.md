<!-- LK ERP submodule design -->
# M15.04 · Overtime and premiums

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Shift supervisor** — Request extra hours and maintain the supporting records in `premium_segment`.
- **Review** — Department head handles exceptions and controlled decisions within the assigned scope.
- **Report** — Overtime by department and premium class. Filter by permitted organization, status and date. Drill through to `overtime` and its source evidence.

## Workflow

1. Request extra hours.
2. Confirm actual work.
3. Split premium periods.
4. Approve payroll inputs.

**Business rule** — Prevent the same minute being paid twice unless an explicit stacking rule permits it.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M15.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Shift supervisor"]) --> S0["Request extra hours"]
    S0 --> S1["Confirm actual work"]
    S1 --> S2["Split premium periods"]
    S2 --> S3["Approve payroll inputs"]
    S3 --> R(["Review outcome M15.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.overtime`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Shift supervisor, Department head | Only assigned records and permitted fields |
| `.create`, `.update` | Shift supervisor | New or returned drafts only. System events remain append-only |
| `.submit` | Shift supervisor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Department head | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Department head | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Department head | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `overtime`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, request_no)`.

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
| `request_no` | text | Required | Request no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `work_date` | date | Required | Work date |
| `requested_minutes` | integer | Required | Requested minutes |
| `reason` | text | Required | Reason |

### `premium_segment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, overtime_id, line_no)`.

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
| `overtime_id` | uuid | Required | FK → `overtime` |
| `line_no` | integer | Required | Stable sequence within parent |
| `time_entry_id` | uuid | Required | FK → [time_entry](../Attendance/Timesheets-and-corrections.md) |
| `category` | text | Required | Category |
| `approved_minutes` | integer | Required | Approved minutes |
| `multiplier` | decimal(20,10) | Required | Multiplier |
| `rule_ref` | text | Required | Rule ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md)
- **Used by** — No additional direct record links.
- **M15.04-A** — Run the workflow through “Approve payroll inputs”. Confirm the outcome in the overtime by department and premium class report and inspect the actor, timestamp and source revision.
- **M15.04-B** — Prevent the same minute being paid twice unless an explicit stacking rule permits it. Verify the affected records and audit trail after this case.
- **M15.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.overtime.approve`. Expect no disclosed record, no business update and a logged denial.
