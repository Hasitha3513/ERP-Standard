<!-- LK ERP submodule design -->
# M32.03 · Snapshots and refresh

[Reporting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Data operator** — Capture cutoff and maintain the supporting records in `refresh_step`.
- **Review** — Data owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Refresh lag and failed sources. Filter by permitted organization, status and date. Drill through to `report_snapshot` and its source evidence.

## Workflow

1. Capture cutoff.
2. Refresh sources.
3. Validate completeness.
4. Swap published snapshot.

**Business rule** — Keep the last complete snapshot visible with a stale marker if any required source fails.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M32.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Data operator"]) --> S0["Capture cutoff"]
    S0 --> S1["Refresh sources"]
    S1 --> S2["Validate completeness"]
    S2 --> S3["Swap published snapshot"]
    S3 --> R(["Review outcome M32.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `reporting.report_snapshot`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Data operator, Data owner | Only assigned records and permitted fields |
| `.create`, `.update` | Data operator | New or returned drafts only. System events remain append-only |
| `.submit` | Data operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Data owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Reporting service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Data owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Data owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `report_snapshot`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, snapshot_no)`.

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
| `snapshot_no` | text | Required | Snapshot no |
| `metric_id` | uuid | Required | FK → [metric](../Reporting/Metrics-and-models.md) |
| `as_of` | timestamptz | Required | As of |
| `watermark` | timestamptz | Required | Watermark |
| `checksum` | text | Required | Checksum |

### `refresh_step`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, report_snapshot_id, line_no)`.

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
| `report_snapshot_id` | uuid | Required | FK → `report_snapshot` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Source ref |
| `started_at` | timestamptz | Required | Started at |
| `finished_at` | timestamptz | Optional | Finished at |
| `rows_loaded` | integer | Required | Rows loaded |
| `error_code` | text | Optional | Error code |

## Dependencies and acceptance checks

- **References** — [Reporting · Metrics and models](../Reporting/Metrics-and-models.md)
- **Used by** — No additional direct record links.
- **M32.03-A** — Run the workflow through “Swap published snapshot”. Confirm the outcome in the refresh lag and failed sources report and inspect the actor, timestamp and source revision.
- **M32.03-B** — Keep the last complete snapshot visible with a stale marker if any required source fails. Verify the affected records and audit trail after this case.
- **M32.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `reporting.report_snapshot.approve`. Expect no disclosed record, no business update and a logged denial.
