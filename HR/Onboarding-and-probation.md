<!-- LK ERP submodule design -->
# M14.07 · Onboarding and probation

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR coordinator** — Prepare equipment and maintain the supporting records in `onboarding_task`.
- **Review** — Line manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Onboarding completion and overdue tasks. Filter by permitted organization, status and date. Drill through to `onboarding` and its source evidence.

## Workflow

1. Prepare equipment.
2. Assign applications.
3. Confirm induction.
4. Review probation.
5. Record decision.

**Business rule** — Missing mandatory induction prevents completion. A probation extension needs a dated decision and new review date.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR coordinator"]) --> S0["Prepare equipment"]
    S0 --> S1["Assign applications"]
    S1 --> S2["Confirm induction"]
    S2 --> S3["Review probation"]
    S3 --> S4["Record decision"]
    S4 --> R(["Review outcome M14.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.onboarding`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR coordinator, Line manager | Only assigned records and permitted fields |
| `.create`, `.update` | HR coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | HR coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Line manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Line manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Line manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `onboarding`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `start_date` | date | Required | Start date |
| `review_due` | date | Required | Review due |

### `onboarding_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, onboarding_id, line_no)`.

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
| `onboarding_id` | uuid | Required | FK → `onboarding` |
| `line_no` | integer | Required | Stable sequence within parent |
| `task` | text | Required | Task |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due` | date | Required | Due |
| `completed_at` | timestamptz | Optional | Completed at |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M14.07-A** — Run the workflow through “Record decision”. Confirm the outcome in the onboarding completion and overdue tasks report and inspect the actor, timestamp and source revision.
- **M14.07-B** — Missing mandatory induction prevents completion. A probation extension needs a dated decision and new review date. Verify the affected records and audit trail after this case.
- **M14.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.onboarding.approve`. Expect no disclosed record, no business update and a logged denial.
