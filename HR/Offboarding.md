<!-- LK ERP submodule design -->
# M14.13 · Offboarding

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR officer** — Record notice and maintain the supporting records in `clearance`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pending clearance and leaver register. Filter by permitted organization, status and date. Drill through to `separation` and its source evidence.

## Workflow

1. Record notice.
2. Plan handover.
3. Recover assets.
4. Notify payroll.
5. Revoke access on exit.
6. Archive.

**Business rule** — A disputed asset must not keep login access active after exit. Track recovery independently.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.13

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR officer"]) --> S0["Record notice"]
    S0 --> S1["Plan handover"]
    S1 --> S2["Recover assets"]
    S2 --> S3["Notify payroll"]
    S3 --> S4["Revoke access on exit"]
    S4 --> S5["Archive"]
    S5 --> R(["Review outcome M14.13-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.separation`.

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

Restrict the full record to the assigned function. Require explicit field access for `separation.reason`, `clearance.notes`.

## Database tables and fields


### `separation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, exit_no)`.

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
| `exit_no` | text | Required | Exit no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `notice_on` | date | Required | Notice on |
| `last_day` | date | Required | Last day |
| `reason` | text | Required | Reason · Restricted |
| `settlement_due` | date | Required | Settlement due |

### `clearance`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, separation_id, line_no)`.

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
| `separation_id` | uuid | Required | FK → `separation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `department` | text | Required | Department |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `cleared_at` | timestamptz | Optional | Cleared at |
| `outstanding` | decimal(20,4) | Required | Outstanding |
| `notes` | text | Optional | Notes · Restricted |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Payroll · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md)
- **M14.13-A** — Run the workflow through “Archive”. Confirm the outcome in the pending clearance and leaver register report and inspect the actor, timestamp and source revision.
- **M14.13-B** — A disputed asset must not keep login access active after exit. Track recovery independently. Verify the affected records and audit trail after this case.
- **M14.13-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.separation.approve`. Expect no disclosed record, no business update and a logged denial.
