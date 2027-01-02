<!-- LK ERP submodule design -->
# M03.10 · Document sequences

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Company administrator** — Configure series and maintain the supporting records in `number_issue`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Sequence continuity report. Filter by permitted organization, status and date. Drill through to `number_series` and its source evidence.

## Workflow

1. Configure series.
2. Lock counter.
3. Allocate on finalization.
4. Record issue or void.

**Business rule** — Parallel finalization must issue distinct numbers. Preserve void reasons and never reuse gaps.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Company administrator"]) --> S0["Configure series"]
    S0 --> S1["Lock counter"]
    S1 --> S2["Allocate on finalization"]
    S2 --> D{"Issue successful?"}
    D -->|Yes| Y(["Record issued number"])
    D -->|No| N(["Retain void evidence"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `master_data.number_series`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Company administrator, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Company administrator | New or returned drafts only. System events remain append-only |
| `.submit` | Company administrator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `number_series`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, series_code)`.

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
| `series_code` | text | Required | Series code |
| `resource` | text | Required | Resource |
| `fiscal_year` | integer | Required | Fiscal year |
| `prefix` | text | Required | Prefix |
| `next_value` | integer | Required | Next value |

### `number_issue`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, number_series_id, line_no)`. Do not repeat a number_value within a series.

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
| `number_series_id` | uuid | Required | FK → `number_series` |
| `line_no` | integer | Required | Stable sequence within parent |
| `number_value` | integer | Required | Number value |
| `source_ref` | text | Required | Source ref |
| `issued_at` | timestamptz | Required | Issued at |
| `void_reason` | text | Optional | Void reason |

## Dependencies and acceptance checks

- **References** — No additional direct record links.
- **Used by** — No additional direct record links.
- **M03.10-A** — Run the workflow through “Record issue or void”. Confirm the outcome in the sequence continuity report report and inspect the actor, timestamp and source revision.
- **M03.10-B** — Parallel finalization must issue distinct numbers. Preserve void reasons and never reuse gaps. Verify the affected records and audit trail after this case.
- **M03.10-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.number_series.approve`. Expect no disclosed record, no business update and a logged denial.
