<!-- LK ERP submodule design -->
# M33.04 · Bank and clock adapters

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration operator** — Map bank or clock identifiers and maintain the supporting records in `adapter_run`.
- **Review** — Integration owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Connector freshness and unmapped identifiers. Filter by permitted organization, status and date. Drill through to `adapter` and its source evidence.

## Workflow

1. Map bank or clock identifiers.
2. Fetch incremental records.
3. Validate counts.
4. Acknowledge durable ingest.

**Business rule** — Advance the cursor only after durable processing. Replay a window without duplicating punches or bank movements.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M33.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration operator"]) --> S0["Map bank or clock identifiers"]
    S0 --> S1["Fetch incremental records"]
    S1 --> S2["Validate counts"]
    S2 --> S3["Acknowledge durable ingest"]
    S3 --> R(["Review outcome M33.04-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.adapter`.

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

Require explicit field access for `adapter.vault_ref`.

## Database tables and fields


### `adapter`

Primary key `(tenant_id, id)`. Unique `(tenant_id, adapter_code)`.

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
| `adapter_code` | text | Required | Adapter code |
| `kind` | text | Required | Kind |
| `external_system` | text | Required | External system |
| `vault_ref` | text | Required | Vault ref · Restricted |
| `timezone` | text | Required | Timezone |

### `adapter_run`

Primary key `(tenant_id, id)`. Unique `(tenant_id, adapter_id, line_no)`.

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
| `adapter_id` | uuid | Required | FK → `adapter` |
| `line_no` | integer | Required | Stable sequence within parent |
| `cursor_from` | text | Required | Cursor from |
| `cursor_to` | text | Optional | Cursor to |
| `started_at` | timestamptz | Required | Started at |
| `finished_at` | timestamptz | Optional | Finished at |
| `accepted` | integer | Required | Accepted |
| `rejected` | integer | Required | Rejected |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M33.04-A** — Run the workflow through “Acknowledge durable ingest”. Confirm the outcome in the connector freshness and unmapped identifiers report and inspect the actor, timestamp and source revision.
- **M33.04-B** — Advance the cursor only after durable processing. Replay a window without duplicating punches or bank movements. Verify the affected records and audit trail after this case.
- **M33.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.adapter.approve`. Expect no disclosed record, no business update and a logged denial.
