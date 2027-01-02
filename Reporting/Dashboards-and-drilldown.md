<!-- LK ERP submodule design -->
# M32.02 · Dashboards and drilldown

[Reporting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **BI analyst** — Choose metrics and maintain the supporting records in `widget`.
- **Review** — Data owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Dashboard access and metric freshness. Filter by permitted organization, status and date. Drill through to `dashboard` and its source evidence.

## Workflow

1. Choose metrics.
2. Configure filters.
3. Preview role scope.
4. Publish.
5. Open detail.

**Business rule** — Apply the same row and field permissions to totals, tooltips, filters and detail links.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M32.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["BI analyst"]) --> S0["Choose metrics"]
    S0 --> S1["Configure filters"]
    S1 --> S2["Preview role scope"]
    S2 --> S3["Publish"]
    S3 --> S4["Open detail"]
    S4 --> R(["Review outcome M32.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `reporting.dashboard`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | BI analyst, Data owner | Only assigned records and permitted fields |
| `.create`, `.update` | BI analyst | New or returned drafts only. System events remain append-only |
| `.submit` | BI analyst | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Data owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Reporting service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Data owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Data owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `dashboard`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, dashboard_code)`.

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
| `dashboard_code` | text | Required | Dashboard code |
| `title` | text | Required | Title |
| `audience_id` | uuid | Required | FK → [access_role](../Identity/Roles-and-grants.md) |
| `published_at` | timestamptz | Optional | Published at |

### `widget`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, dashboard_id, line_no)`.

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
| `dashboard_id` | uuid | Required | FK → `dashboard` |
| `line_no` | integer | Required | Stable sequence within parent |
| `metric_id` | uuid | Required | FK → [metric](../Reporting/Metrics-and-models.md) |
| `chart_type` | text | Required | Chart type |
| `filters` | jsonb | Required | Filters |
| `drill_target` | text | Optional | Drill target |
| `display_order` | integer | Required | Display order |

## Dependencies and acceptance checks

- **References** — [Identity · Roles and grants](../Identity/Roles-and-grants.md), [Reporting · Metrics and models](../Reporting/Metrics-and-models.md)
- **Used by** — [Reporting · Schedules and exports](../Reporting/Schedules-and-exports.md)
- **M32.02-A** — Run the workflow through “Open detail”. Confirm the outcome in the dashboard access and metric freshness report and inspect the actor, timestamp and source revision.
- **M32.02-B** — Apply the same row and field permissions to totals, tooltips, filters and detail links. Verify the affected records and audit trail after this case.
- **M32.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `reporting.dashboard.approve`. Expect no disclosed record, no business update and a logged denial.
