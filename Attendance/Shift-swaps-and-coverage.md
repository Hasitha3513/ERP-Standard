# M15.07 · Shift swaps and coverage

[Attendance overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Roster coordinator** — Request exchange. Record the source, business context and supporting details.
- **Shift supervisor** — Publish roster change. Resolve disputed items with a documented decision.
- **Review queue** — Unfilled shifts and rejected swaps. Show status, owner, affected source and unresolved differences.

## Workflow

1. Request exchange.
2. Confirm both employees.
3. Check skills and rest constraints.
4. Approve.
5. Publish roster change.

**Business rule** — Keep the original roster if either consent is missing or payroll inputs are frozen.

## V2 activity · UC-M15.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Roster coordinator"]) --> S0["Request exchange"]
    S0 --> S1["Confirm both employees"]
    S1 --> S2["Check skills and rest constraints"]
    S2 --> S3["Approve"]
    S3 --> S4["Publish roster change"]
    S4 --> R(["Review outcome M15.07-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `attendance.shift_swap`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Roster coordinator, Shift supervisor | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Roster coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Shift supervisor | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Attendance service | Apply the authorized outcome once |
| `.reverse` | Shift supervisor | Request a linked correction where permitted |
| `.export` | Separately authorized Shift supervisor | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `shift_swap`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, request_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `request_no` | text | Required | Request no |
| `original_id` | uuid | Required | FK → [roster](../Attendance/Shifts-and-rosters.md) |
| `replacement_id` | uuid | Required | FK → [roster](../Attendance/Shifts-and-rosters.md) |
| `requested_at` | timestamptz | Required | Requested at |

### `swap_decision`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shift_swap_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `shift_swap_id` | uuid | Required | FK → `shift_swap` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `consent` | boolean | Required | Consent |
| `decision_time` | timestamptz | Required | Decision time |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [employment](../HR/Contracts-and-appointments.md), [roster](../Attendance/Shifts-and-rosters.md)
- **M15.07-A** — Both staff agree but one lacks a required competency. Keep both original assignments.
- **M15.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M15.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
