<!-- LK ERP submodule design -->
# M04.02 · Approval inbox

[Workflow overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Workflow coordinator** — Submit revision and maintain the supporting records in `approval_task`, `approval_history`.
- **Review** — Assigned approver handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pending decisions and rejected requests. Filter by permitted organization, status and date. Drill through to `approval_case` and its source evidence.

## Workflow

1. Submit revision.
2. Resolve reviewers.
3. Decide each mandatory step.
4. Notify source.

**Business rule** — Reject stale approvals and self-approval. A returned request must be resubmitted as a new revision.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M04.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Workflow coordinator"]) --> S0["Submit revision"]
    S0 --> S1["Resolve reviewers"]
    S1 --> S2["Decide each mandatory step"]
    S2 --> S3["Notify source"]
    S3 --> R(["Review outcome M04.02-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `workflow.approval_case`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Workflow coordinator, Assigned approver | Only assigned records and permitted fields |
| `.create`, `.update` | Workflow coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | Workflow coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Assigned approver | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Workflow service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Assigned approver | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Assigned approver | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Only the current routed approver or an eligible active delegate may decide the assigned step. Coordinators cannot substitute their own decision.

## Database tables and fields


### `approval_case`

Primary key `(tenant_id, id)`. Unique `(tenant_id, case_no)`.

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
| `case_no` | text | Required | Case no |
| `company_id` | uuid | Optional | FK → [company](../Master-Data/Companies-and-branches.md) |
| `source_ref` | text | Required | Source ref |
| `source_version` | integer | Required | Source version |
| `approval_policy_id` | uuid | Required | FK → [approval_policy](../Workflow/Approval-policies.md) |
| `requested_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `exception_reason` | text | Optional | Explanation for routing exception |

### `approval_task`

Primary key `(tenant_id, id)`. Unique `(tenant_id, approval_case_id, line_no)`. Also enforce uniqueness on `tenant_id, approval_case_id, step_no, assigned_to_id`.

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
| `approval_case_id` | uuid | Required | FK → `approval_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `step_no` | integer | Required | Step no |
| `assigned_to_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due_at` | timestamptz | Required | Due at |
| `decision` | text | Optional | Decision |
| `reason` | text | Optional | Reason |

### `approval_history`

Primary key `(tenant_id, id)`. Unique `(tenant_id, approval_case_id, line_no)`.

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
| `approval_case_id` | uuid | Required | FK → `approval_case` |
| `line_no` | integer | Required | Stable sequence within parent |
| `approval_task_id` | uuid | Required | FK → `approval_task` |
| `actor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `action` | text | Required | Action |
| `decided_at` | timestamptz | Required | Decided at |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Workflow · Approval policies](../Workflow/Approval-policies.md), [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M04.02-A** — Run the workflow through “Notify source”. Confirm the outcome in the pending decisions and rejected requests report and inspect the actor, timestamp and source revision.
- **M04.02-B** — Reject stale approvals and self-approval. A returned request must be resubmitted as a new revision. Verify the affected records and audit trail after this case.
- **M04.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `workflow.approval_case.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md)
