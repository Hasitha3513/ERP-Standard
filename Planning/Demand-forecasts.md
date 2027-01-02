# M35.01 · Demand forecasts

[Planning overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Demand planner** — Select historical demand. Record the source, business context and supporting details.
- **Sales lead** — Publish dated forecast. Resolve disputed items with a documented decision.
- **Review queue** — Forecast accuracy and bias by horizon. Show status, owner, affected source and unresolved differences.

## Workflow

1. Select historical demand.
2. Flag promotions and lost sales.
3. Estimate baseline.
4. Review exceptions.
5. Publish dated forecast.

**Business rule** — Keep original predictions for accuracy review. An override of zero differs from a missing override.

## V2 activity · UC-M35.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Demand planner"]) --> S0["Select historical demand"]
    S0 --> S1["Flag promotions and lost sales"]
    S1 --> S2["Estimate baseline"]
    S2 --> S3["Review exceptions"]
    S3 --> S4["Publish dated forecast"]
    S4 --> R(["Review outcome M35.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `planning.demand_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Demand planner, Sales lead | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Demand planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Sales lead | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Planning service | Apply the authorized outcome once |
| `.reverse` | Sales lead | Request a linked correction where permitted |
| `.export` | Separately authorized Sales lead | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `demand_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, forecast_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `forecast_no` | text | Required | Forecast no |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `horizon_from` | date | Required | Horizon from |
| `horizon_to` | date | Required | Horizon to |
| `scenario` | text | Required | Scenario |

### `forecast_bucket`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, demand_plan_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `demand_plan_id` | uuid | Required | FK → `demand_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `starts` | date | Required | Starts |
| `baseline` | decimal(20,6) | Required | Baseline |
| `override_qty` | decimal(20,6) | Optional | Override qty |
| `override_reason` | text | Optional | Override reason |
| `firm_order_consumption` | decimal(20,6) | Required | Quantity of firm orders already included in the forecast |

## Dependencies and acceptance checks

- **References** — [variant](../Master-Data/Products-and-variants.md), [warehouse](../Warehouse/Sites-zones-and-bins.md)
- **M35.01-A** — Forecast 90 and 110 for actuals 100 and 100. Absolute error is 20 across 200 actual units even though signed error cancels.
- **M35.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M35.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Planning · Sales and operations planning](../Planning/Sales-and-operations-planning.md)
