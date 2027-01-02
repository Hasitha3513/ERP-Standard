<!-- LK ERP submodule design -->
# M04.04 · Escalations and reminders

[Workflow overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Workflow coordinator** — Start business clock and maintain the supporting records in `escalation_step`.
- **Review** — Process owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Breaches and escalation age. Filter by permitted organization, status and date. Drill through to `escalation_rule` and its source evidence.

## Workflow

1. Start business clock.
2. Send reminder.
3. Escalate overdue task.
4. Record resolution.

**Business rule** — A completed task cannot trigger a delayed reminder. Escalation never implies approval.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M04.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Workflow coordinator"]) --> S0["Start business clock"]
    S0 --> S1["Send reminder"]
    S1 --> S2["Escalate overdue task"]
    S2 --> S3["Record resolution"]
    S3 --> R(["Review outcome M04.04-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `workflow.escalation_rule`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Workflow coordinator, Process owner | Only assigned records and permitted fields |
| `.create`, `.update` | Workflow coordinator | New or returned drafts only. System events remain append-only |
| `.submit` | Workflow coordinator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Process owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Workflow service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Process owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Process owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `escalation_rule`

Primary key `(tenant_id, id)`. Unique `(tenant_id, rule_code)`.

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
| `rule_code` | text | Required | Rule code |
| `approval_policy_id` | uuid | Required | FK → [approval_policy](../Workflow/Approval-policies.md) |
| `calendar_id` | uuid | Required | FK → [calendar](../Master-Data/Calendars-and-holidays.md) |

### `escalation_step`

Primary key `(tenant_id, id)`. Unique `(tenant_id, escalation_rule_id, line_no)`.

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
| `escalation_rule_id` | uuid | Required | FK → `escalation_rule` |
| `line_no` | integer | Required | Stable sequence within parent |
| `after_minutes` | integer | Required | After minutes |
| `recipient_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `channel` | text | Required | Channel |
| `action` | text | Required | Action |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md), [Workflow · Approval policies](../Workflow/Approval-policies.md), [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md)
- **Used by** — No additional direct record links.
- **M04.04-A** — Run the workflow through “Record resolution”. Confirm the outcome in the breaches and escalation age report and inspect the actor, timestamp and source revision.
- **M04.04-B** — A completed task cannot trigger a delayed reminder. Escalation never implies approval. Verify the affected records and audit trail after this case.
- **M04.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `workflow.escalation_rule.approve`. Expect no disclosed record, no business update and a logged denial.
