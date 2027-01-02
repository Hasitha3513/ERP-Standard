<!-- LK ERP submodule design -->
# M06.03 · Dispatch and receipts

[Notifications overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Messaging operator** — Resolve audience and maintain the supporting records in `delivery_attempt`.
- **Review** — Communications lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Bounce rate and retry backlog. Filter by permitted organization, status and date. Drill through to `delivery_message` and its source evidence.

## Workflow

1. Resolve audience.
2. Queue authorized message.
3. Dispatch.
4. Reconcile receipt.
5. Retry eligible failures.

**Business rule** — Use a distinct event key per recipient and channel. Repeated receipts cannot reopen delivered messages.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M06.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Messaging operator"]) --> S0["Resolve audience"]
    S0 --> S1["Queue authorized message"]
    S1 --> S2["Dispatch"]
    S2 --> S3["Reconcile receipt"]
    S3 --> S4["Retry eligible failures"]
    S4 --> R(["Review outcome M06.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `notifications.delivery_message`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Messaging operator, Communications lead | Only assigned records and permitted fields |
| `.create`, `.update` | Messaging operator | New or returned drafts only. System events remain append-only |
| `.submit` | Messaging operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Communications lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Notifications service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Communications lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Communications lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `delivery_message.recipient_ref`.

## Database tables and fields


### `delivery_message`

Primary key `(tenant_id, id)`. Unique `(tenant_id, event_key)`.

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
| `event_key` | text | Required | Event key |
| `message_revision_id` | uuid | Required | FK → [message_revision](../Notifications/Message-templates.md) |
| `recipient_ref` | text | Required | Recipient ref · Restricted |
| `queued_at` | timestamptz | Required | Queued at |

### `delivery_attempt`

Primary key `(tenant_id, id)`. Unique `(tenant_id, delivery_message_id, line_no)`. Also enforce uniqueness on `tenant_id, delivery_message_id, attempt`.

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
| `delivery_message_id` | uuid | Required | FK → `delivery_message` |
| `line_no` | integer | Required | Stable sequence within parent |
| `attempt` | integer | Required | Attempt |
| `provider_ref` | text | Optional | Provider ref |
| `sent_at` | timestamptz | Optional | Sent at |
| `outcome` | text | Required | Outcome |
| `error_code` | text | Optional | Error code |

## Dependencies and acceptance checks

- **References** — [Notifications · Message templates](../Notifications/Message-templates.md)
- **Used by** — No additional direct record links.
- **M06.03-A** — Run the workflow through “Retry eligible failures”. Confirm the outcome in the bounce rate and retry backlog report and inspect the actor, timestamp and source revision.
- **M06.03-B** — Use a distinct event key per recipient and channel. Repeated receipts cannot reopen delivered messages. Verify the affected records and audit trail after this case.
- **M06.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `notifications.delivery_message.approve`. Expect no disclosed record, no business update and a logged denial.
