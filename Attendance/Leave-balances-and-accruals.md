<!-- LK ERP submodule design -->
# M15.05 · Leave balances and accruals

[Attendance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Leave administrator** — Allocate entitlement and maintain the supporting records in `leave_movement`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Available, reserved and expiring leave. Filter by permitted organization, status and date. Drill through to `leave_account` and its source evidence.

## Workflow

1. Allocate entitlement.
2. Accrue service credit.
3. Apply usage.
4. Expire or carry forward.

**Business rule** — Apply carry-forward limits by dated policy. Reject duplicate monthly accruals for one employment and leave type.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M15.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Leave administrator"]) --> S0["Allocate entitlement"]
    S0 --> S1["Accrue service credit"]
    S1 --> S2["Apply usage"]
    S2 --> D{"Eligible for carry forward?"}
    D -->|Yes| Y(["Carry allowed balance"])
    D -->|No| N(["Expire ineligible balance"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `attendance.leave_account`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Leave administrator, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | Leave administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Leave administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Attendance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

Employees may inspect their own balances. The leave administrator can propose adjustments but cannot certify their own balance.

## Database tables and fields


### `leave_account`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, account_no)`.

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
| `account_no` | text | Required | Account no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `leave_type` | text | Required | Leave type |
| `year_start` | date | Required | Year start |
| `unit_label` | text | Required | Unit label |

### `leave_movement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, leave_account_id, line_no)`.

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
| `leave_account_id` | uuid | Required | FK → `leave_account` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `effective_on` | date | Required | Effective on |
| `signed_units` | decimal(20,6) | Required | Signed units |
| `expires` | date | Optional | Expires |
| `source_ref` | text | Required | Source ref |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md)
- **Used by** — [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md)
- **M15.05-A** — Run the workflow through “Expire or carry forward”. Confirm the outcome in the available, reserved and expiring leave report and inspect the actor, timestamp and source revision.
- **M15.05-B** — Apply carry-forward limits by dated policy. Reject duplicate monthly accruals for one employment and leave type. Verify the affected records and audit trail after this case.
- **M15.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `attendance.leave_account.approve`. Expect no disclosed record, no business update and a logged denial.
