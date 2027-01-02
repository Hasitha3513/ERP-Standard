<!-- LK ERP submodule design -->
# M04.01 · Approval policies

[Workflow overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Process designer** — Define trigger and maintain the supporting records in `approval_band`.
- **Review** — Process owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Routing coverage by value band. Filter by permitted organization, status and date. Drill through to `approval_policy` and its source evidence.

## Workflow

1. Define trigger.
2. Add approval levels.
3. Simulate thresholds.
4. Publish policy.

**Business rule** — Use inclusive lower and exclusive upper bounds. A missing route must hold the request.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M04.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Process designer"]) --> S0["Define trigger"]
    S0 --> S1["Add approval levels"]
    S1 --> S2["Simulate thresholds"]
    S2 --> S3["Publish policy"]
    S3 --> R(["Review outcome M04.01-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `workflow.approval_policy`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Process designer, Process owner | Only assigned records and permitted fields |
| `.create`, `.update` | Process designer | New or returned drafts only. System events remain append-only |
| `.submit` | Process designer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Process owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Workflow service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Process owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Process owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `approval_policy`

Primary key `(tenant_id, id)`. Unique `(tenant_id, policy_code, revision)`.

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
| `policy_code` | text | Required | Policy code |
| `resource` | text | Required | Resource |
| `revision` | integer | Required | Revision |
| `effective_from` | date | Required | Effective from |

### `approval_band`

Primary key `(tenant_id, id)`. Unique `(tenant_id, approval_policy_id, line_no)`.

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
| `approval_policy_id` | uuid | Required | FK → `approval_policy` |
| `line_no` | integer | Required | Stable sequence within parent |
| `min_amount` | decimal(20,4) | Required | Min amount |
| `max_amount` | decimal(20,4) | Optional | Max amount |
| `access_role_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `step_no` | integer | Required | Step no |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md)
- **Used by** — [Workflow · Approval inbox](../Workflow/Approval-inbox.md), [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md)
- **M04.01-A** — Run the workflow through “Publish policy”. Confirm the outcome in the routing coverage by value band report and inspect the actor, timestamp and source revision.
- **M04.01-B** — Use inclusive lower and exclusive upper bounds. A missing route must hold the request. Verify the affected records and audit trail after this case.
- **M04.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `workflow.approval_policy.approve`. Expect no disclosed record, no business update and a logged denial.
