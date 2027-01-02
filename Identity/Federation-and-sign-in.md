<!-- LK ERP submodule design -->
# M02.01 · Federation and sign-in

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Security administrator** — Configure issuer and maintain the supporting records in `login_attempt`.
- **Review** — Security lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Sign-in failures by provider. Filter by permitted organization, status and date. Drill through to `identity_provider` and its source evidence.

## Workflow

1. Configure issuer.
2. Validate callback.
3. Verify identity and MFA.
4. Resolve active membership.

**Business rule** — Reject an unexpected issuer or absent membership. Log failure codes without credentials.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M02.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Security administrator"]) --> S0["Configure issuer"]
    S0 --> S1["Validate callback"]
    S1 --> S2["Verify identity and MFA"]
    S2 --> S3["Resolve active membership"]
    S3 --> R(["Review outcome M02.01-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.identity_provider`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Security administrator, Security lead | Only assigned records and permitted fields |
| `.create`, `.update` | Security administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Security administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Security lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Identity service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Security lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Security lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `identity_provider.vault_ref`, `login_attempt.subject_ref`.

## Database tables and fields


### `identity_provider`

Primary key `(tenant_id, id)`. Unique `(tenant_id, provider_code)`.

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
| `provider_code` | text | Required | Provider code |
| `issuer` | text | Required | Issuer |
| `client_ref` | text | Required | Client ref |
| `vault_ref` | text | Required | Vault ref · Restricted |
| `mfa_required` | boolean | Required | Mfa required |

### `login_attempt`

Primary key `(tenant_id, id)`. Unique `(tenant_id, identity_provider_id, line_no)`.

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
| `identity_provider_id` | uuid | Required | FK → `identity_provider` |
| `line_no` | integer | Required | Stable sequence within parent |
| `subject_ref` | text | Required | Subject ref · Restricted |
| `occurred_at` | timestamptz | Required | Occurred at |
| `result` | text | Required | Result |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M02.01-A** — Run the workflow through “Resolve active membership”. Confirm the outcome in the sign-in failures by provider report and inspect the actor, timestamp and source revision.
- **M02.01-B** — Reject an unexpected issuer or absent membership. Log failure codes without credentials. Verify the affected records and audit trail after this case.
- **M02.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.identity_provider.approve`. Expect no disclosed record, no business update and a logged denial.
