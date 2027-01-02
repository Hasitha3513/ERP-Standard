<!-- LK ERP submodule design -->
# M02.03 · Roles and grants

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Security administrator** — Define duties and maintain the supporting records in `role_permission`, `role_conflict`.
- **Review** — Access reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Role permission matrix. Filter by permitted organization, status and date. Drill through to `access_role` and its source evidence.

## Workflow

1. Define duties.
2. Select resource actions.
3. Check incompatible pairs.
4. Publish role.

**Business rule** — A wildcard cannot bypass a restricted field or the tenant boundary. Review existing assignees after changes.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M02.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Security administrator"]) --> S0["Define duties"]
    S0 --> S1["Select resource actions"]
    S1 --> S2["Check incompatible pairs"]
    S2 --> S3["Publish role"]
    S3 --> R(["Review outcome M02.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.access_role`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Security administrator, Access reviewer | Only assigned records and permitted fields |
| `.create`, `.update` | Security administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Security administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Access reviewer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Identity service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Access reviewer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Access reviewer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `access_role`

Primary key `(tenant_id, id)`. Unique `(tenant_id, role_code)`.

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
| `role_code` | text | Required | Role code |
| `label` | text | Required | Label |
| `privileged` | boolean | Required | Privileged |

### `role_permission`

Primary key `(tenant_id, id)`. Unique `(tenant_id, access_role_id, line_no)`. Also enforce uniqueness on `tenant_id, access_role_id, resource, action, row_filter`.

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
| `access_role_id` | uuid | Required | FK → `access_role` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `action` | text | Required | Action |
| `row_filter` | text | Required | Row filter |
| `field_policy` | text | Required | Field policy |

### `role_conflict`

Primary key `(tenant_id, id)`. Unique `(tenant_id, access_role_id, line_no)`.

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
| `access_role_id` | uuid | Required | FK → `access_role` |
| `line_no` | integer | Required | Stable sequence within parent |
| `incompatible_id` | uuid | Required | FK → `access_role` |
| `resource` | text | Required | Resource |
| `reason` | text | Required | Reason |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md), [Workflow · Approval policies](../Workflow/Approval-policies.md), [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md), [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md), [Identity · Role assignments](../Identity/Role-assignments.md), [Identity · Service accounts](../Identity/Service-accounts.md)
- **M02.03-A** — Run the workflow through “Publish role”. Confirm the outcome in the role permission matrix report and inspect the actor, timestamp and source revision.
- **M02.03-B** — A wildcard cannot bypass a restricted field or the tenant boundary. Review existing assignees after changes. Verify the affected records and audit trail after this case.
- **M02.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.access_role.approve`. Expect no disclosed record, no business update and a logged denial.
