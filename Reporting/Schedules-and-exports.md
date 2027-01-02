<!-- LK ERP submodule design -->
# M32.04 · Schedules and exports

[Reporting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Report scheduler** — Resolve schedule and maintain the supporting records in `report_delivery`.
- **Review** — Data owner handles exceptions and controlled decisions within the assigned scope.
- **Report** — Delivery failures and export audit. Filter by permitted organization, status and date. Drill through to `report_schedule` and its source evidence.

## Workflow

1. Resolve schedule.
2. Recheck recipient grants.
3. Render scoped data.
4. Deliver expiring link.
5. Purge output.

**Business rule** — A revoked recipient cannot download a scheduled export. Never send unrestricted payroll data to a group list.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M32.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Report scheduler"]) --> S0["Resolve schedule"]
    S0 --> S1["Recheck recipient grants"]
    S1 --> S2["Render scoped data"]
    S2 --> S3["Deliver expiring link"]
    S3 --> S4["Purge output"]
    S4 --> R(["Review outcome M32.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `reporting.report_schedule`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Report scheduler, Data owner | Only assigned records and permitted fields |
| `.create`, `.update` | Report scheduler | New or returned drafts only. System events remain append-only |
| `.submit` | Report scheduler | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Data owner | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Reporting service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Data owner | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Data owner | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `report_delivery.recipient_ref`, `report_delivery.object_ref`.

## Database tables and fields


### `report_schedule`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, schedule_no)`.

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
| `schedule_no` | text | Required | Schedule no |
| `dashboard_id` | uuid | Required | FK → [dashboard](../Reporting/Dashboards-and-drilldown.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `timezone` | text | Required | Timezone |
| `recurrence` | text | Required | Recurrence |
| `format` | text | Required | Format |

### `report_delivery`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, report_schedule_id, line_no)`.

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
| `report_schedule_id` | uuid | Required | FK → `report_schedule` |
| `line_no` | integer | Required | Stable sequence within parent |
| `recipient_ref` | text | Required | Recipient ref · Restricted |
| `run_at` | timestamptz | Required | Run at |
| `object_ref` | text | Optional | Object ref · Restricted |
| `expires_at` | timestamptz | Optional | Expires at |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M32.04-A** — Run the workflow through “Purge output”. Confirm the outcome in the delivery failures and export audit report and inspect the actor, timestamp and source revision.
- **M32.04-B** — A revoked recipient cannot download a scheduled export. Never send unrestricted payroll data to a group list. Verify the affected records and audit trail after this case.
- **M32.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `reporting.report_schedule.approve`. Expect no disclosed record, no business update and a logged denial.
