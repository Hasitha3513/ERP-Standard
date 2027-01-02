<!-- LK ERP submodule design -->
# M33.01 · API clients and scopes

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration developer** — Register client and maintain the supporting records in `api_scope`.
- **Review** — Security lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — API usage and throttled calls. Filter by permitted organization, status and date. Drill through to `api_client` and its source evidence.

## Workflow

1. Register client.
2. Approve endpoints.
3. Bind tenant and scopes.
4. Test throttling.
5. Activate.

**Business rule** — Scope cannot exceed the service identity. Reject missing context and audit denied methods.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M33.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration developer"]) --> S0["Register client"]
    S0 --> S1["Approve endpoints"]
    S1 --> S2["Bind tenant and scopes"]
    S2 --> S3["Test throttling"]
    S3 --> S4["Activate"]
    S4 --> R(["Review outcome M33.01-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.api_client`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Integration developer, Security lead | Only assigned records and permitted fields |
| `.create`, `.update` | Integration developer | New or returned drafts only. System events remain append-only |
| `.submit` | Integration developer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Security lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Integrations service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Security lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Security lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

A client cannot grant itself endpoints or increase its rate limit. Secret material stays outside ERP tables.

## Database tables and fields


### `api_client`

Primary key `(tenant_id, id)`. Unique `(tenant_id, client_no)`.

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
| `client_no` | text | Required | Client no |
| `service_account_id` | uuid | Required | FK → [service_account](../Identity/Service-accounts.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `rate_limit` | integer | Required | Rate limit |
| `expires_at` | timestamptz | Required | Expires at |

### `api_scope`

Primary key `(tenant_id, id)`. Unique `(tenant_id, api_client_id, line_no)`.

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
| `api_client_id` | uuid | Required | FK → `api_client` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `method` | text | Required | Method |
| `access_role_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `scope_filter` | text | Required | Scope filter |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md), [Identity · Memberships](../Identity/Memberships.md), [Identity · Service accounts](../Identity/Service-accounts.md)
- **Used by** — No additional direct record links.
- **M33.01-A** — Run the workflow through “Activate”. Confirm the outcome in the api usage and throttled calls report and inspect the actor, timestamp and source revision.
- **M33.01-B** — Scope cannot exceed the service identity. Reject missing context and audit denied methods. Verify the affected records and audit trail after this case.
- **M33.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.api_client.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Integrations · Interface version changes](../Integrations/Interface-version-changes.md)
