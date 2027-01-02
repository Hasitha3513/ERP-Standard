<!-- LK ERP submodule design -->
# M15.01 · Shifts and rosters

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Roster planner** — Define shift and breaks and maintain the supporting records in `roster`.
- **Review** — Shift supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Shift coverage and conflicts. Filter by permitted organization, status and date. Drill through to `shift` and its source evidence.

## Workflow

1. Define shift and breaks.
2. Allocate staff.
3. Check overlaps.
4. Publish roster.

**Business rule** — Validate actual start and end instants across midnight. Reject overlapping shifts even with different work dates.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M15.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Roster planner"]) --> S0["Define shift and breaks"]
    S0 --> S1["Allocate staff"]
    S1 --> S2["Check overlaps"]
    S2 --> S3["Publish roster"]
    S3 --> R(["Review outcome M15.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.shift`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Roster planner, Shift supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Roster planner | New or returned drafts only. System events remain append-only |
| `.submit` | Roster planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Shift supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Shift supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Shift supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `shift`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shift_code)`.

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
| `shift_code` | text | Required | Shift code |
| `starts_local` | time | Required | Starts local |
| `ends_local` | time | Required | Ends local |
| `overnight` | boolean | Required | Overnight |
| `unpaid_minutes` | integer | Required | Unpaid minutes |

### `roster`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shift_id, line_no)`.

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
| `shift_id` | uuid | Required | FK → `shift` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `work_date` | date | Required | Work date |
| `site_ref` | text | Required | Site ref |
| `calendar_id` | uuid | Required | FK → [calendar](../Master-Data/Calendars-and-holidays.md) |

## Dependencies and acceptance checks

- **References** — [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md), [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md)
- **M15.01-A** — Run the workflow through “Publish roster”. Confirm the outcome in the shift coverage and conflicts report and inspect the actor, timestamp and source revision.
- **M15.01-B** — Validate actual start and end instants across midnight. Reject overlapping shifts even with different work dates. Verify the affected records and audit trail after this case.
- **M15.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.shift.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Attendance · Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md)
