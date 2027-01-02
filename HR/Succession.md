<!-- LK ERP submodule design -->
# M14.12 · Succession

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Talent manager** — Identify critical role and maintain the supporting records in `successor`.
- **Review** — HR director handles exceptions and controlled decisions within the assigned scope.
- **Report** — Critical roles without ready cover. Filter by permitted organization, status and date. Drill through to `succession_plan` and its source evidence.

## Workflow

1. Identify critical role.
2. Nominate candidates.
3. Assess readiness.
4. Agree development.
5. Revisit coverage.

**Business rule** — Do not imply appointment from nomination. Exclude ended contracts from available successors.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.12

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Talent manager"]) --> S0["Identify critical role"]
    S0 --> S1["Nominate candidates"]
    S1 --> S2["Assess readiness"]
    S2 --> S3["Agree development"]
    S3 --> S4["Revisit coverage"]
    S4 --> R(["Review outcome M14.12-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.succession_plan`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Talent manager, HR director | Only assigned records and permitted fields |
| `.create`, `.update` | Talent manager | New or returned drafts only. System events remain append-only |
| `.submit` | Talent manager | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | HR director | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | HR director | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized HR director | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `successor.readiness`, `successor.development_action`.

## Database tables and fields


### `succession_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `position_id` | uuid | Required | FK → [position](../HR/Workforce-planning.md) |
| `criticality` | text | Required | Criticality |
| `review_on` | date | Required | Review on |

### `successor`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, succession_plan_id, line_no)`.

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
| `succession_plan_id` | uuid | Required | FK → `succession_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `readiness` | text | Required | Readiness · Restricted |
| `development_action` | text | Required | Development action · Restricted |
| `target_date` | date | Required | Target date |

## Dependencies and acceptance checks

- **References** — [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [HR · Workforce planning](../HR/Workforce-planning.md)
- **Used by** — No additional direct record links.
- **M14.12-A** — Run the workflow through “Revisit coverage”. Confirm the outcome in the critical roles without ready cover report and inspect the actor, timestamp and source revision.
- **M14.12-B** — Do not imply appointment from nomination. Exclude ended contracts from available successors. Verify the affected records and audit trail after this case.
- **M14.12-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.succession_plan.approve`. Expect no disclosed record, no business update and a logged denial.
