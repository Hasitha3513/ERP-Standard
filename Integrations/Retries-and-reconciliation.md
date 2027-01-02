<!-- LK ERP submodule design -->
# M33.05 · Retries and reconciliation

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Integration operator** — Check idempotency and maintain the supporting records in `job_attempt`, `message_receipt`.
- **Review** — Integration owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Dead letters and oldest pending job. Filter by permitted organization, status and date. Drill through to `integration_job` and its source evidence.

## Workflow

1. Check idempotency.
2. Execute job.
3. Back off on transient failure.
4. Quarantine repeated failures.
5. Authorize replay.

**Business rule** — A reused key with changed content is a conflict. Check uncertain payment outcomes before replay.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M33.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Integration operator"]) --> S0["Check idempotency"]
    S0 --> S1["Execute job"]
    S1 --> S2["Back off on transient failure"]
    S2 --> S3["Quarantine repeated failures"]
    S3 --> S4["Authorize replay"]
    S4 --> R(["Review outcome M33.05-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.integration_job`.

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

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `integration_job`

Primary key `(tenant_id, id)`. Unique `(tenant_id, job_key)`.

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
| `job_key` | text | Required | Job key |
| `resource` | text | Required | Resource |
| `direction` | text | Required | Direction |
| `payload_hash` | text | Required | Payload hash |
| `source_ref` | text | Required | Source ref |
| `correlation_ref` | text | Required | Correlation ref |

### `job_attempt`

Primary key `(tenant_id, id)`. Unique `(tenant_id, integration_job_id, line_no)`. Also enforce uniqueness on `tenant_id, integration_job_id, attempt_no`.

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
| `integration_job_id` | uuid | Required | FK → `integration_job` |
| `line_no` | integer | Required | Stable sequence within parent |
| `attempt_no` | integer | Required | Attempt no |
| `started_at` | timestamptz | Required | Started at |
| `ended_at` | timestamptz | Optional | Ended at |
| `result` | text | Required | Result |
| `error_code` | text | Optional | Error code |
| `next_at` | timestamptz | Optional | Next at |

### `message_receipt`

Primary key `(tenant_id, id)`. Unique `(tenant_id, integration_job_id, line_no)`. Also enforce uniqueness on `tenant_id, integration_job_id, consumer, event_key`.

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
| `integration_job_id` | uuid | Required | FK → `integration_job` |
| `line_no` | integer | Required | Stable sequence within parent |
| `consumer` | text | Required | Consumer |
| `event_key` | text | Required | Event key |
| `received_at` | timestamptz | Required | Received at |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M33.05-A** — Run the workflow through “Authorize replay”. Confirm the outcome in the dead letters and oldest pending job report and inspect the actor, timestamp and source revision.
- **M33.05-B** — A reused key with changed content is a conflict. Check uncertain payment outcomes before replay. Verify the affected records and audit trail after this case.
- **M33.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.integration_job.approve`. Expect no disclosed record, no business update and a logged denial.
