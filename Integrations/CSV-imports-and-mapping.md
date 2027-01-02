<!-- LK ERP submodule design -->
# M33.03 · CSV imports and mapping

[Integrations overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Import operator** — Select mapping and maintain the supporting records in `import_row`.
- **Review** — Data steward handles exceptions and controlled decisions within the assigned scope.
- **Report** — Accepted and rejected import rows. Filter by permitted organization, status and date. Drill through to `import_batch` and its source evidence.

## Workflow

1. Select mapping.
2. Validate dry run.
3. Correct rejected rows.
4. Approve totals.
5. Commit valid batch.

**Business rule** — Reject duplicate source keys and detect file changes after preview. Preserve row number and reason for every rejection.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M33.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Import operator"]) --> S0["Select mapping"]
    S0 --> S1["Validate dry run"]
    S1 --> S2["Correct rejected rows"]
    S2 --> S3["Approve totals"]
    S3 --> S4["Commit valid batch"]
    S4 --> R(["Review outcome M33.03-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `integrations.import_batch`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Import operator, Data steward | Only assigned records and permitted fields |
| `.create`, `.update` | Import operator | New or returned drafts only. System events remain append-only |
| `.submit` | Import operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Data steward | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Integrations service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Data steward | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Data steward | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `import_batch`

Primary key `(tenant_id, id)`. Unique `(tenant_id, batch_no)`.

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
| `batch_no` | text | Required | Batch no |
| `resource` | text | Required | Resource |
| `file_revision_id` | uuid | Required | FK → [file_revision](../Documents/Attachments-and-versions.md) |
| `mapping_version` | integer | Required | Mapping version |
| `checksum` | text | Required | Checksum |

### `import_row`

Primary key `(tenant_id, id)`. Unique `(tenant_id, import_batch_id, line_no)`. Also enforce uniqueness on `tenant_id, import_batch_id, row_no`.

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
| `import_batch_id` | uuid | Required | FK → `import_batch` |
| `line_no` | integer | Required | Stable sequence within parent |
| `row_no` | integer | Required | Row no |
| `external_key` | text | Required | External key |
| `validation_result` | text | Required | Validation result |
| `error_field` | text | Optional | Error field |
| `target_ref` | text | Optional | Target ref |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — No additional direct record links.
- **M33.03-A** — Run the workflow through “Commit valid batch”. Confirm the outcome in the accepted and rejected import rows report and inspect the actor, timestamp and source revision.
- **M33.03-B** — Reject duplicate source keys and detect file changes after preview. Preserve row number and reason for every rejection. Verify the affected records and audit trail after this case.
- **M33.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `integrations.import_batch.approve`. Expect no disclosed record, no business update and a logged denial.
