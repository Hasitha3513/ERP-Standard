<!-- LK ERP submodule design -->
# M19.06 · Offline synchronization

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Store operator** — Cache signed price revision and maintain the supporting records in `sync_item`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Offline backlog and stock conflicts. Filter by permitted organization, status and date. Drill through to `pos_device` and its source evidence.

## Workflow

1. Cache signed price revision.
2. Queue device transactions.
3. Reconnect.
4. Deduplicate.
5. Resolve conflicts.

**Business rule** — Keep a stable sequence per device. Reject different payloads under a used key and show unsynced receipts at close.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M19.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Store operator"]) --> S0["Cache signed price revision"]
    S0 --> S1["Queue device transactions"]
    S1 --> S2["Reconnect"]
    S2 --> S3["Deduplicate"]
    S3 --> S4["Resolve conflicts"]
    S4 --> R(["Review outcome M19.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.pos_device`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Store operator, Store manager | Only assigned records and permitted fields |
| `.create`, `.update` | Store operator | New or returned drafts only. System events remain append-only |
| `.submit` | Store operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Store manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped POS service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Store manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Store manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `pos_device`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, device_code)`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `device_code` | text | Required | Device code |
| `register_code` | text | Required | Register code |
| `last_sequence` | integer | Required | Last sequence |
| `last_sync` | timestamptz | Optional | Last sync |

### `sync_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_device_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, pos_device_id, local_sequence`.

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
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `pos_device_id` | uuid | Required | FK → `pos_device` |
| `line_no` | integer | Required | Stable sequence within parent |
| `local_sequence` | integer | Required | Local sequence |
| `payload_hash` | text | Required | Payload hash |
| `local_time` | timestamptz | Required | Local time |
| `server_ref` | text | Optional | Server ref |
| `conflict_reason` | text | Optional | Conflict reason |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M19.06-A** — Run the workflow through “Resolve conflicts”. Confirm the outcome in the offline backlog and stock conflicts report and inspect the actor, timestamp and source revision.
- **M19.06-B** — Keep a stable sequence per device. Reject different payloads under a used key and show unsynced receipts at close. Verify the affected records and audit trail after this case.
- **M19.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.pos_device.approve`. Expect no disclosed record, no business update and a logged denial.
