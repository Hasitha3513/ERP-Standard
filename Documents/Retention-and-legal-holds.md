<!-- LK ERP submodule design -->
# M05.04 · Retention and legal holds

[Documents overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Records officer** — Classify record and maintain the supporting records in `legal_hold`.
- **Review** — Privacy lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Records due for disposal. Filter by permitted organization, status and date. Drill through to `retention_rule` and its source evidence.

## Workflow

1. Classify record.
2. Calculate disposal date.
3. Check active holds.
4. Authorize disposal.

**Business rule** — Any unreleased hold blocks deletion across all revisions. Preserve disposal evidence separately.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M05.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Records officer"]) --> S0["Classify record"]
    S0 --> S1["Calculate disposal date"]
    S1 --> S2["Check active holds"]
    S2 --> S3["Authorize disposal"]
    S3 --> R(["Review outcome M05.04-A"])
```

## Permissions

Scope — Selected tenant and permitted organizational scope. Permission prefix — `documents.retention_rule`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Records officer, Privacy lead | Only assigned records and permitted fields |
| `.create`, `.update` | Records officer | New or returned drafts only. System events remain append-only |
| `.submit` | Records officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Privacy lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Documents service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Privacy lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Privacy lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `retention_rule`

Primary key `(tenant_id, id)`. Unique `(tenant_id, rule_code)`.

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
| `rule_code` | text | Required | Rule code |
| `category` | text | Required | Category |
| `retention_days` | integer | Required | Retention days |
| `trigger_event` | text | Required | Trigger event |

### `legal_hold`

Primary key `(tenant_id, id)`. Unique `(tenant_id, retention_rule_id, line_no)`.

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
| `retention_rule_id` | uuid | Required | FK → `retention_rule` |
| `line_no` | integer | Required | Stable sequence within parent |
| `document_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `reason` | text | Required | Reason |
| `imposed_at` | timestamptz | Required | Imposed at |
| `released_at` | timestamptz | Optional | Released at |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md)
- **Used by** — [Compliance · Audit trail and evidence](../Compliance/Audit-trail-and-evidence.md)
- **M05.04-A** — Run the workflow through “Authorize disposal”. Confirm the outcome in the records due for disposal report and inspect the actor, timestamp and source revision.
- **M05.04-B** — Any unreleased hold blocks deletion across all revisions. Preserve disposal evidence separately. Verify the affected records and audit trail after this case.
- **M05.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `documents.retention_rule.approve`. Expect no disclosed record, no business update and a logged denial.
