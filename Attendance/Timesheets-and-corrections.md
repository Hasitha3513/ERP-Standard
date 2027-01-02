<!-- LK ERP submodule design -->
# M15.03 · Timesheets and corrections

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Timekeeper** — Pair punches and maintain the supporting records in `time_entry`.
- **Review** — Shift supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Worked time and correction history. Filter by permitted organization, status and date. Drill through to `timesheet` and its source evidence.

## Workflow

1. Pair punches.
2. Compute minutes.
3. Resolve missing punches.
4. Authorize corrections.
5. Freeze totals.

**Business rule** — 22:00 to 06:00 minus 30 unpaid minutes yields 450 minutes. Unmatched punches cannot enter final totals.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M15.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Timekeeper"]) --> S0["Pair punches"]
    S0 --> S1["Compute minutes"]
    S1 --> S2["Resolve missing punches"]
    S2 --> S3["Authorize corrections"]
    S3 --> S4["Freeze totals"]
    S4 --> R(["Review outcome M15.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.timesheet`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Timekeeper, Shift supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | Timekeeper | New or returned drafts only. System events remain append-only |
| `.submit` | Timekeeper | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Shift supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Shift supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Shift supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `timesheet`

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
| `period_start` | date | Required | Period start |
| `period_end` | date | Required | Period end |

### `time_entry`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, timesheet_id, line_no)`.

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
| `timesheet_id` | uuid | Required | FK → `timesheet` |
| `line_no` | integer | Required | Stable sequence within parent |
| `roster_id` | uuid | Required | FK → [roster](../Attendance/Shifts-and-rosters.md) |
| `clock_in` | timestamptz | Required | Clock in |
| `clock_out` | timestamptz | Optional | Clock out |
| `unpaid_minutes` | integer | Required | Unpaid minutes |
| `worked_minutes` | integer | Required | Worked minutes |
| `correction_reason` | text | Optional | Correction reason |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md)
- **Used by** — [Attendance · Overtime and premiums](../Attendance/Overtime-and-premiums.md)
- **M15.03-A** — Run the workflow through “Freeze totals”. Confirm the outcome in the worked time and correction history report and inspect the actor, timestamp and source revision.
- **M15.03-B** — 22:00 to 06:00 minus 30 unpaid minutes yields 450 minutes. Unmatched punches cannot enter final totals. Verify the affected records and audit trail after this case.
- **M15.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.timesheet.approve`. Expect no disclosed record, no business update and a logged denial.
