<!-- LK ERP submodule design -->
# M01.03 · Support access

[Platform overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Support lead** — Record ticket and maintain the supporting records in `support_scope`.
- **Review** — Tenant owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Support access history. Filter by permitted organization, status and date. Drill through to `support_grant` and its source evidence.

## Workflow

1. Record ticket.
2. Request minimal scope.
3. Obtain consent.
4. Start timed session.
5. Revoke session.

**Business rule** — Reject expired grants during active sessions. Log each read with ticket number and operator.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M01.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Support lead"]) --> S0["Record ticket"]
    S0 --> S1["Request minimal scope"]
    S1 --> S2["Obtain consent"]
    S2 --> S3["Start timed session"]
    S3 --> S4["Revoke session"]
    S4 --> R(["Review outcome M01.03-A"])
```

## Permissions

Scope — Provider metadata for the selected tenant only. Permission prefix — `platform.support_grant`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Support lead, Tenant owner | Only assigned records and permitted fields |
| `.create`, `.update` | Support lead | New or returned drafts only. System events remain append-only |
| `.submit` | Support lead | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Tenant owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Platform service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Tenant owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Tenant owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `support_grant`

Primary key `(tenant_id, id)`. Unique `(tenant_id, ticket_no)`.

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
| `ticket_no` | text | Required | Ticket no |
| `operator_ref` | text | Required | Operator ref |
| `purpose` | text | Required | Purpose |
| `expires_at` | timestamptz | Required | Expires at |

### `support_scope`

Primary key `(tenant_id, id)`. Unique `(tenant_id, support_grant_id, line_no)`.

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
| `support_grant_id` | uuid | Required | FK → `support_grant` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `action` | text | Required | Action |
| `branch_ref` | text | Optional | Branch ref |
| `masked` | boolean | Required | Masked |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M01.03-A** — Run the workflow through “Revoke session”. Confirm the outcome in the support access history report and inspect the actor, timestamp and source revision.
- **M01.03-B** — Reject expired grants during active sessions. Log each read with ticket number and operator. Verify the affected records and audit trail after this case.
- **M01.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `platform.support_grant.approve`. Expect no disclosed record, no business update and a logged denial.
