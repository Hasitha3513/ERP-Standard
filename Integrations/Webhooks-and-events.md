<!-- LK ERP submodule design -->
# M33.02 · Webhooks and events

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration developer** — Register approved endpoint and maintain the supporting records in `hook_attempt`.
- **Review** — Integration owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pending deliveries and endpoint errors. Filter by permitted organization, status and date. Drill through to `webhook` and its source evidence.

## Workflow

1. Register approved endpoint.
2. Verify ownership.
3. Publish event.
4. Record acknowledgement.
5. Retry transient errors.

**Business rule** — One event reference persists across attempts. Reject unapproved destinations and redact secret headers.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M33.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration developer"]) --> S0["Register approved endpoint"]
    S0 --> S1["Verify ownership"]
    S1 --> S2["Publish event"]
    S2 --> S3["Record acknowledgement"]
    S3 --> S4["Retry transient errors"]
    S4 --> R(["Review outcome M33.02-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.webhook`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Integration developer, Integration owner | Only assigned records and permitted fields |
| `.create`, `.update` | Integration developer | New or returned drafts only. System events remain append-only |
| `.submit` | Integration developer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Integration owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Integrations service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Integration owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Integration owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `webhook.endpoint`, `webhook.vault_ref`.

## Database tables and fields


### `webhook`

Primary key `(tenant_id, id)`. Unique `(tenant_id, hook_no)`.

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
| `hook_no` | text | Required | Hook no |
| `event_type` | text | Required | Event type |
| `endpoint` | text | Required | Endpoint · Restricted |
| `vault_ref` | text | Required | Vault ref · Restricted |
| `schema_version` | integer | Required | Schema version |

### `hook_attempt`

Primary key `(tenant_id, id)`. Unique `(tenant_id, webhook_id, line_no)`. Also enforce uniqueness on `tenant_id, webhook_id, event_ref, attempt`.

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
| `webhook_id` | uuid | Required | FK → `webhook` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_ref` | text | Required | Event ref |
| `attempt` | integer | Required | Attempt |
| `sent_at` | timestamptz | Required | Sent at |
| `response_code` | integer | Optional | Response code |
| `next_retry` | timestamptz | Optional | Next retry |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M33.02-A** — Run the workflow through “Retry transient errors”. Confirm the outcome in the pending deliveries and endpoint errors report and inspect the actor, timestamp and source revision.
- **M33.02-B** — One event reference persists across attempts. Reject unapproved destinations and redact secret headers. Verify the affected records and audit trail after this case.
- **M33.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.webhook.approve`. Expect no disclosed record, no business update and a logged denial.
