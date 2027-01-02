<!-- LK ERP submodule design -->
# M32.01 · Metrics and models

[Reporting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **BI analyst** — Define business meaning and maintain the supporting records in `metric_source`.
- **Review** — Data owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Metric catalogue and reconciliation results. Filter by permitted organization, status and date. Drill through to `metric` and its source evidence.

## Workflow

1. Define business meaning.
2. Select authorized sources.
3. Compare totals.
4. Publish version.

**Business rule** — Block aggregations that duplicate source lines across joins. Validate net sales against credits and invoices.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M32.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["BI analyst"]) --> S0["Define business meaning"]
    S0 --> S1["Select authorized sources"]
    S1 --> S2["Compare totals"]
    S2 --> S3["Publish version"]
    S3 --> R(["Review outcome M32.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `reporting.metric`.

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


### `metric`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, metric_code, revision)`.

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
| `metric_code` | text | Required | Metric code |
| `label` | text | Required | Label |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `revision` | integer | Required | Revision |
| `grain` | text | Required | Grain |

### `metric_source`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, metric_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, metric_id, resource, measure, filter_rule`.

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
| `metric_id` | uuid | Required | FK → `metric` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `measure` | text | Required | Measure |
| `filter_rule` | text | Required | Filter rule |
| `aggregation` | text | Required | Aggregation |
| `refresh_interval` | integer | Required | Refresh interval |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md), [Reporting · Snapshots and refresh](../Reporting/Snapshots-and-refresh.md)
- **M32.01-A** — Run the workflow through “Publish version”. Confirm the outcome in the metric catalogue and reconciliation results report and inspect the actor, timestamp and source revision.
- **M32.01-B** — Block aggregations that duplicate source lines across joins. Validate net sales against credits and invoices. Verify the affected records and audit trail after this case.
- **M32.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `reporting.metric.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Reporting · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) · [Strategy · Objectives and targets](../Strategy/Objectives-and-targets.md)
