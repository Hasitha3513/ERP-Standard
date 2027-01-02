<!-- LK ERP submodule design -->
# M02.06 · Service accounts

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration administrator** — Register workload and maintain the supporting records in `service_key`, `service_grant`.
- **Review** — Security lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Service credentials nearing expiry. Filter by permitted organization, status and date. Drill through to `service_account` and its source evidence.

## Workflow

1. Register workload.
2. Grant narrow role.
3. Issue key reference.
4. Rotate.
5. Disable.

**Business rule** — Disable keys when the owner loses authorization. Never persist plaintext secrets.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M02.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration administrator"]) --> S0["Register workload"]
    S0 --> S1["Grant narrow role"]
    S1 --> S2["Issue key reference"]
    S2 --> S3["Rotate"]
    S3 --> S4["Disable"]
    S4 --> R(["Review outcome M02.06-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.service_account`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Integration administrator, Security lead | Only assigned records and permitted fields |
| `.create`, `.update` | Integration administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Integration administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Security lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Identity service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Security lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Security lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `service_key.vault_ref`.

## Database tables and fields


### `service_account`

Primary key `(tenant_id, id)`. Unique `(tenant_id, client_code)`.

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
| `client_code` | text | Required | Client code |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `purpose` | text | Required | Purpose |
| `valid_to` | date | Required | Valid to |

### `service_key`

Primary key `(tenant_id, id)`. Unique `(tenant_id, service_account_id, line_no)`.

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
| `service_account_id` | uuid | Required | FK → `service_account` |
| `line_no` | integer | Required | Stable sequence within parent |
| `vault_ref` | text | Required | Vault ref · Restricted |
| `fingerprint` | text | Required | Fingerprint |
| `issued_at` | timestamptz | Required | Issued at |
| `expires_at` | timestamptz | Required | Expires at |

### `service_grant`

Primary key `(tenant_id, id)`. Unique `(tenant_id, service_account_id, line_no)`.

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
| `service_account_id` | uuid | Required | FK → `service_account` |
| `line_no` | integer | Required | Stable sequence within parent |
| `access_role_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `expires_at` | timestamptz | Required | Expires at |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md)
- **M02.06-A** — Run the workflow through “Disable”. Confirm the outcome in the service credentials nearing expiry report and inspect the actor, timestamp and source revision.
- **M02.06-B** — Disable keys when the owner loses authorization. Never persist plaintext secrets. Verify the affected records and audit trail after this case.
- **M02.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.service_account.approve`. Expect no disclosed record, no business update and a logged denial.
