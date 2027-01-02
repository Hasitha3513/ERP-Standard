<!-- LK ERP submodule design -->
# M33.06 · Transactional outbox

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration operator** — Commit business change and event together and maintain the supporting records in `outbox_event`.
- **Review** — Integration owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Pending publications and delivery delay. Filter by permitted organization, status and date. Drill through to `event_stream` and its source evidence.

## Workflow

1. Commit business change and event together.
2. Claim pending event.
3. Publish message.
4. Save acknowledgement.
5. Reconcile consumers.

**Business rule** — A failed source transaction produces no event. A crash after delivery may repeat the same event key and must not repeat its business effect.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M33.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration operator"]) --> S0["Commit business change and event together"]
    S0 --> S1["Claim pending event"]
    S1 --> S2["Publish message"]
    S2 --> S3["Save acknowledgement"]
    S3 --> S4["Reconcile consumers"]
    S4 --> R(["Review outcome M33.06-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.event_stream`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Integration operator, Integration owner | Only assigned records and permitted fields |
| `.create`, `.update` | Integration operator | New or returned drafts only. System events remain append-only |
| `.submit` | Integration operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Integration owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Integrations service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Integration owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Integration owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `outbox_event.payload_ref`.

Only the source service creates event rows and only the publisher changes delivery status. Operator edits are limited to stream configuration.

## Database tables and fields


### `event_stream`

Primary key `(tenant_id, id)`. Unique `(tenant_id, stream_code)`.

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
| `stream_code` | text | Required | Stream code |
| `producer` | text | Required | Producer |
| `schema_version` | integer | Required | Schema version |

### `outbox_event`

Primary key `(tenant_id, id)`. Unique `(tenant_id, event_stream_id, line_no)`. Require unique event_key within tenant.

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
| `event_stream_id` | uuid | Required | FK → `event_stream` |
| `line_no` | integer | Required | Stable sequence within parent |
| `event_key` | text | Required | Event key |
| `aggregate_ref` | text | Required | Aggregate ref |
| `aggregate_version` | integer | Required | Aggregate version |
| `occurred_at` | timestamptz | Required | Occurred at |
| `payload_ref` | text | Required | Payload ref · Restricted |
| `delivered_at` | timestamptz | Optional | Delivered at |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M33.06-A** — Run the workflow through “Reconcile consumers”. Confirm the outcome in the pending publications and delivery delay report and inspect the actor, timestamp and source revision.
- **M33.06-B** — A failed source transaction produces no event. A crash after delivery may repeat the same event key and must not repeat its business effect. Verify the affected records and audit trail after this case.
- **M33.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.event_stream.approve`. Expect no disclosed record, no business update and a logged denial.
