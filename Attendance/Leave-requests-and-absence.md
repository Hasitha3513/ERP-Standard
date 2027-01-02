<!-- LK ERP submodule design -->
# M15.06 · Leave requests and absence

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Employee** — Request time off and maintain the supporting records in `leave_day`.
- **Review** — Line manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Team availability and uncovered absences. Filter by permitted organization, status and date. Drill through to `leave_request` and its source evidence.

## Workflow

1. Request time off.
2. Check roster and entitlement.
3. Reserve balance.
4. Decide request.
5. Apply or release reservation.

**Business rule** — Exclude non-working days under the selected policy. Prevent overlapping partial days and restrict medical evidence to HR.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M15.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Employee"]) --> S0["Request time off"]
    S0 --> S1["Check roster and entitlement"]
    S1 --> S2["Reserve balance"]
    S2 --> S3["Decide request"]
    S3 --> D{"Approved?"}
    D -->|Yes| Y(["Apply leave"])
    D -->|No| N(["Release reservation"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.leave_request`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Employee, Line manager | Only assigned records and permitted fields |
| `.create`, `.update` | Employee | New or returned drafts only. System events remain append-only |
| `.submit` | Employee | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Line manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Line manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Line manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `leave_request.reason`.

The supervisor sees dates and coverage. Only the designated HR reviewer may open supporting medical records.

## Database tables and fields


### `leave_request`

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
| `leave_account_id` | uuid | Required | FK → [leave_account](../Attendance/Leave-balances-and-accruals.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `reason` | text | Optional | Reason · Restricted |
| `attachment_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `leave_day`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, leave_request_id, line_no)`.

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
| `leave_request_id` | uuid | Required | FK → `leave_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `work_date` | date | Required | Work date |
| `fraction` | decimal(20,6) | Required | Fraction |
| `roster_id` | uuid | Optional | FK → [roster](../Attendance/Shifts-and-rosters.md) |
| `paid` | boolean | Required | Paid |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Attendance · Leave balances and accruals](../Attendance/Leave-balances-and-accruals.md), [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md)
- **Used by** — No additional direct record links.
- **M15.06-A** — Run the workflow through “Apply or release reservation”. Confirm the outcome in the team availability and uncovered absences report and inspect the actor, timestamp and source revision.
- **M15.06-B** — Exclude non-working days under the selected policy. Prevent overlapping partial days and restrict medical evidence to HR. Verify the affected records and audit trail after this case.
- **M15.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.leave_request.approve`. Expect no disclosed record, no business update and a logged denial.
