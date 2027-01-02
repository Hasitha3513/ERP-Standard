<!-- LK ERP submodule design -->
# M14.08 · Transfers and promotions

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR officer** — Request transfer and maintain the supporting records in `move_review`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Movement history by department. Filter by permitted organization, status and date. Drill through to `staff_move` and its source evidence.

## Workflow

1. Request transfer.
2. Obtain releasing and receiving decisions.
3. Schedule effective date.
4. Update scope and payroll allocation.

**Business rule** — Preserve prior manager and cost allocation until effective date. Prevent simultaneous contradictory transfers.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR officer"]) --> S0["Request transfer"]
    S0 --> S1["Obtain releasing and receiving decisions"]
    S1 --> S2["Schedule effective date"]
    S2 --> S3["Update scope and payroll allocation"]
    S3 --> R(["Review outcome M14.08-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.staff_move`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR officer, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | HR officer | New or returned drafts only. System events remain append-only |
| `.submit` | HR officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `staff_move`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, move_no)`.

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
| `move_no` | text | Required | Move no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `old_position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `new_position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `effective_on` | date | Required | Effective on |
| `reason` | text | Required | Reason |

### `move_review`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, staff_move_id, line_no)`.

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
| `staff_move_id` | uuid | Required | FK → `staff_move` |
| `line_no` | integer | Required | Stable sequence within parent |
| `department` | text | Required | Department |
| `decision` | text | Required | Decision |
| `reviewer_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decided_at` | timestamptz | Required | Decided at |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md), [HR · Workforce planning](../HR/Workforce-planning.md)
- **Used by** — No additional direct record links.
- **M14.08-A** — Run the workflow through “Update scope and payroll allocation”. Confirm the outcome in the movement history by department report and inspect the actor, timestamp and source revision.
- **M14.08-B** — Preserve prior manager and cost allocation until effective date. Prevent simultaneous contradictory transfers. Verify the affected records and audit trail after this case.
- **M14.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.staff_move.approve`. Expect no disclosed record, no business update and a logged denial.
