<!-- LK ERP submodule design -->
# M04.03 · Delegation

[Workflow overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Role holder** — Nominate deputy and maintain the supporting records in `delegated_action`.
- **Review** — Department head handles exceptions and controlled decisions within the assigned scope.
- **Report** — Active substitutions and expiry. Filter by permitted organization, status and date. Drill through to `delegation` and its source evidence.

## Workflow

1. Nominate deputy.
2. Check conflicts.
3. Enable window.
4. Expire automatically.

**Business rule** — Prevent delegation loops. A deputy cannot exceed the principal’s current limit.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M04.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Role holder"]) --> S0["Nominate deputy"]
    S0 --> S1["Check conflicts"]
    S1 --> S2["Enable window"]
    S2 --> S3["Expire automatically"]
    S3 --> R(["Review outcome M04.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `workflow.delegation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Role holder, Department head | Only assigned records and permitted fields |
| `.create`, `.update` | Role holder | New or returned drafts only. System events remain append-only |
| `.submit` | Role holder | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Department head | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Workflow service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Department head | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Department head | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `delegation`

Primary key `(tenant_id, id)`. Unique `(tenant_id, delegation_no)`.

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
| `delegation_no` | text | Required | Delegation no |
| `principal_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `deputy_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |

### `delegated_action`

Primary key `(tenant_id, id)`. Unique `(tenant_id, delegation_id, line_no)`.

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
| `delegation_id` | uuid | Required | FK → `delegation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `action` | text | Required | Action |
| `ceiling` | decimal(20,4) | Optional | Ceiling |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M04.03-A** — Run the workflow through “Expire automatically”. Confirm the outcome in the active substitutions and expiry report and inspect the actor, timestamp and source revision.
- **M04.03-B** — Prevent delegation loops. A deputy cannot exceed the principal’s current limit. Verify the affected records and audit trail after this case.
- **M04.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `workflow.delegation.approve`. Expect no disclosed record, no business update and a logged denial.
