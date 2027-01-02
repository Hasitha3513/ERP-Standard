<!-- LK ERP submodule design -->
# M31.06 · Audit trail and evidence

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Audit custodian** — Classify business events and maintain the supporting records in `audit_event`.
- **Review** — Independent auditor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Privileged actions and change history. Filter by permitted organization, status and date. Drill through to `audit_stream` and its source evidence.

## Workflow

1. Classify business events.
2. Append masked changes.
3. Correlate actions.
4. Verify integrity.
5. Release scoped evidence.

**Business rule** — Only the trusted writer appends events. Neither the subject nor an auditor can modify prior entries. Denied actions never log credentials.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M31.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Audit custodian"]) --> S0["Classify business events"]
    S0 --> S1["Append masked changes"]
    S1 --> S2["Correlate actions"]
    S2 --> S3["Verify integrity"]
    S3 --> S4["Release scoped evidence"]
    S4 --> R(["Review outcome M31.06-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `compliance.audit_stream`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Audit custodian, Independent auditor | Only assigned records and permitted fields |
| `.create`, `.update` | Audit custodian | New or returned drafts only. System events remain append-only |
| `.submit` | Audit custodian | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Independent auditor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Independent auditor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Independent auditor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

Only the audit writer appends event rows. Draft, approval and correction actions below apply to stream configuration only. The independent auditor must not approve an export concerning their own actions.

## Database tables and fields


### `audit_stream`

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
| `resource` | text | Required | Resource |
| `classification` | text | Required | Classification |
| `retention_rule_id` | uuid | Required | FK → [retention_rule](../Documents/Retention-and-legal-holds.md) |

### `audit_event`

Primary key `(tenant_id, id)`. Unique `(tenant_id, audit_stream_id, line_no)`. Append only. This event has no update transition.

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
| `audit_stream_id` | uuid | Required | FK → `audit_stream` |
| `line_no` | integer | Required | Stable sequence within parent |
| `actor_ref` | text | Required | Actor ref |
| `action` | text | Required | Action |
| `record_ref` | text | Required | Record ref |
| `revision` | integer | Required | Revision |
| `occurred_at` | timestamptz | Required | Occurred at |
| `outcome` | text | Required | Outcome |
| `correlation_ref` | text | Required | Correlation ref |
| `masked_delta` | jsonb | Required | Masked delta |
| `reason` | text | Optional | Reason |

## Dependencies and acceptance checks

- **References** — [Documents · Retention and legal holds](../Documents/Retention-and-legal-holds.md)
- **Used by** — No additional direct record links.
- **M31.06-A** — Run the workflow through “Release scoped evidence”. Confirm the outcome in the privileged actions and change history report and inspect the actor, timestamp and source revision.
- **M31.06-B** — Only the trusted writer appends events. Neither the subject nor an auditor can modify prior entries. Denied actions never log credentials. Verify the affected records and audit trail after this case.
- **M31.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.audit_stream.approve`. Expect no disclosed record, no business update and a logged denial.
