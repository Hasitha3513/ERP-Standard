<!-- LK ERP submodule design -->
# M02.05 · Devices and sessions

[Identity overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Session administrator** — Verify device and maintain the supporting records in `session_event`.
- **Review** — Security lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Concurrent sessions and revoked devices. Filter by permitted organization, status and date. Drill through to `user_session` and its source evidence.

## Workflow

1. Verify device.
2. Issue scoped session.
3. Rotate session.
4. Expire or revoke.

**Business rule** — After revocation a refresh cannot issue another token. A tenant switch requires a new context.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M02.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Session administrator"]) --> S0["Verify device"]
    S0 --> S1["Issue scoped session"]
    S1 --> S2["Rotate session"]
    S2 --> D{"Revoked early?"}
    D -->|Yes| Y(["End session now"])
    D -->|No| N(["Expire at deadline"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `identity.user_session`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Session administrator, Security lead | Only assigned records and permitted fields |
| `.create`, `.update` | Session administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Session administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Security lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Identity service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Security lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Security lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `user_session.device_ref`.

Members can view and terminate their own sessions. A security lead may revoke other sessions in assigned scope.

## Database tables and fields


### `user_session`

Primary key `(tenant_id, id)`. Unique `(tenant_id, session_ref)`.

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
| `session_ref` | text | Required | Session ref |
| `membership_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `device_ref` | text | Required | Device ref · Restricted |
| `authenticated_at` | timestamptz | Required | Authenticated at |
| `expires_at` | timestamptz | Required | Expires at |

### `session_event`

Primary key `(tenant_id, id)`. Unique `(tenant_id, user_session_id, line_no)`.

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
| `user_session_id` | uuid | Required | FK → `user_session` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_type` | text | Required | Event type |
| `event_at` | timestamptz | Required | Event at |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M02.05-A** — Run the workflow through “Expire or revoke”. Confirm the outcome in the concurrent sessions and revoked devices report and inspect the actor, timestamp and source revision.
- **M02.05-B** — After revocation a refresh cannot issue another token. A tenant switch requires a new context. Verify the affected records and audit trail after this case.
- **M02.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `identity.user_session.approve`. Expect no disclosed record, no business update and a logged denial.
