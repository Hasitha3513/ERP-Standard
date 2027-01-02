<!-- LK ERP submodule design -->
# M14.09 · Performance reviews

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Line manager** — Agree goals and maintain the supporting records in `performance_goal`.
- **Review** — HR manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Weighted ratings and pending reviews. Filter by permitted organization, status and date. Drill through to `appraisal` and its source evidence.

## Workflow

1. Agree goals.
2. Record progress.
3. Gather self-review.
4. Moderate ratings.
5. Acknowledge outcome.

**Business rule** — Require weights totaling 100 percent. Save employee disagreement without overwriting the final review.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Line manager"]) --> S0["Agree goals"]
    S0 --> S1["Record progress"]
    S1 --> S2["Gather self-review"]
    S2 --> S3["Moderate ratings"]
    S3 --> S4["Acknowledge outcome"]
    S4 --> R(["Review outcome M14.09-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.appraisal`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Line manager, HR manager | Only assigned records and permitted fields |
| `.create`, `.update` | Line manager | New or returned drafts only. System events remain append-only |
| `.submit` | Line manager | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `performance_goal.comments`.

## Database tables and fields


### `appraisal`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, appraisal_no)`.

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
| `appraisal_no` | text | Required | Appraisal no |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `period_start` | date | Required | Period start |
| `period_end` | date | Required | Period end |
| `reviewer_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `performance_goal`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, appraisal_id, line_no)`.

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
| `appraisal_id` | uuid | Required | FK → `appraisal` |
| `line_no` | integer | Required | Stable sequence within parent |
| `target` | text | Required | Target |
| `measure` | text | Required | Measure |
| `weight` | decimal(20,10) | Required | Weight |
| `score` | decimal(20,6) | Optional | Score |
| `comments` | text | Optional | Comments · Restricted |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M14.09-A** — Run the workflow through “Acknowledge outcome”. Confirm the outcome in the weighted ratings and pending reviews report and inspect the actor, timestamp and source revision.
- **M14.09-B** — Require weights totaling 100 percent. Save employee disagreement without overwriting the final review. Verify the affected records and audit trail after this case.
- **M14.09-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.appraisal.approve`. Expect no disclosed record, no business update and a logged denial.
