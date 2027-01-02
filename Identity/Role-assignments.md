<!-- LK ERP submodule design -->
# M02.04 · Role assignments

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Security administrator** — Request role and maintain the supporting records in `access_review`.
- **Review** — Access reviewer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Conflicting or stale assignments. Filter by permitted organization, status and date. Drill through to `role_assignment` and its source evidence.

## Workflow

1. Request role.
2. Evaluate combined privileges.
3. Authorize time window.
4. Recertify or revoke.

**Business rule** — Block payment maker and sole releaser on the same account even if inherited from different roles.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M02.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Security administrator"]) --> S0["Request role"]
    S0 --> S1["Evaluate combined privileges"]
    S1 --> S2["Authorize time window"]
    S2 --> D{"Grant still approved?"}
    D -->|Yes| Y(["Recertify"])
    D -->|No| N(["Revoke"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.role_assignment`.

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


### `role_assignment`

Primary key `(tenant_id, id)`. Unique `(tenant_id, assignment_no)`.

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
| `assignment_no` | text | Required | Assignment no |
| `membership_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `access_role_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Optional | Ends at |

### `access_review`

Primary key `(tenant_id, id)`. Unique `(tenant_id, role_assignment_id, line_no)`.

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
| `role_assignment_id` | uuid | Required | FK → `role_assignment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `reviewer_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decision` | text | Required | Decision |
| `reviewed_at` | timestamptz | Required | Reviewed at |
| `notes` | text | Optional | Notes |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M02.04-A** — Run the workflow through “Recertify or revoke”. Confirm the outcome in the conflicting or stale assignments report and inspect the actor, timestamp and source revision.
- **M02.04-B** — Block payment maker and sole releaser on the same account even if inherited from different roles. Verify the affected records and audit trail after this case.
- **M02.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.role_assignment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Identity · Access recertification](../Identity/Access-recertification.md)
