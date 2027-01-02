<!-- LK ERP submodule design -->
# M03.06 · Calendars and holidays

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR planner** — Set weekly pattern and maintain the supporting records in `calendar_day`, `work_pattern`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Business days and holiday exceptions. Filter by permitted organization, status and date. Drill through to `calendar` and its source evidence.

## Workflow

1. Set weekly pattern.
2. Import holidays.
3. Review exceptions.
4. Publish working days.

**Business rule** — A date override wins once over the weekly pattern. Protect frozen attendance periods.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR planner"]) --> S0["Set weekly pattern"]
    S0 --> S1["Import holidays"]
    S1 --> S2["Review exceptions"]
    S2 --> S3["Publish working days"]
    S3 --> R(["Review outcome M03.06-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `master_data.calendar`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR planner, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | HR planner | New or returned drafts only. System events remain append-only |
| `.submit` | HR planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `calendar`

Primary key `(tenant_id, id)`. Unique `(tenant_id, calendar_code)`.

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
| `calendar_code` | text | Required | Calendar code |
| `timezone` | text | Required | Timezone |
| `workweek` | jsonb | Required | Workweek |

### `calendar_day`

Primary key `(tenant_id, id)`. Unique `(tenant_id, calendar_id, line_no)`. Also enforce uniqueness on `tenant_id, calendar_id, day`.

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
| `calendar_id` | uuid | Required | FK → `calendar` |
| `line_no` | integer | Required | Stable sequence within parent |
| `day` | date | Required | Day |
| `day_type` | text | Required | Day type |
| `expected_minutes` | integer | Required | Expected minutes |
| `holiday_name` | text | Optional | Holiday name |

### `work_pattern`

Primary key `(tenant_id, id)`. Unique `(tenant_id, calendar_id, line_no)`.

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
| `calendar_id` | uuid | Required | FK → `calendar` |
| `line_no` | integer | Required | Stable sequence within parent |
| `weekday` | integer | Required | Weekday |
| `start_minute` | integer | Required | Start minute |
| `end_minute` | integer | Required | End minute |
| `break_minutes` | integer | Required | Break minutes |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md), [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md), [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md)
- **M03.06-A** — Run the workflow through “Publish working days”. Confirm the outcome in the business days and holiday exceptions report and inspect the actor, timestamp and source revision.
- **M03.06-B** — A date override wins once over the weekly pattern. Protect frozen attendance periods. Verify the affected records and audit trail after this case.
- **M03.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.calendar.approve`. Expect no disclosed record, no business update and a logged denial.
