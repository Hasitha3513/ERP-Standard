# M11.04 · Rolling forecasts and scenarios

[Budgeting overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Budget analyst** — Freeze actual months. Record the source, business context and supporting details.
- **Finance director** — Approve management outlook. Resolve disputed items with a documented decision.
- **Review queue** — Forecast drift and driver sensitivity. Show status, owner, affected source and unresolved differences.

## Workflow

1. Freeze actual months.
2. Revise future drivers.
3. Compare scenarios.
4. Approve management outlook.

**Business rule** — A revised forecast must not overwrite authorized spending limits or replace actuals.

## V2 activity · UC-M11.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Budget analyst"]) --> S0["Freeze actual months"]
    S0 --> S1["Revise future drivers"]
    S1 --> S2["Compare scenarios"]
    S2 --> S3["Approve management outlook"]
    S3 --> R(["Review outcome M11.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `budgeting.forecast_round`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Budget analyst, Finance director | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Budget analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Finance director | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Budgeting service | Apply the authorized outcome once |
| `.reverse` | Finance director | Request a linked correction where permitted |
| `.export` | Separately authorized Finance director | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `forecast_round`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, round_no)`.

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
| `round_no` | text | Required | Round no |
| `budget_id` | uuid | Required | FK → [budget](../Budgeting/Budget-scenarios.md) |
| `as_of` | date | Required | As of |
| `horizon_months` | integer | Required | Horizon months |

### `scenario_driver`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, forecast_round_id, line_no)`.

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
| `forecast_round_id` | uuid | Required | FK → `forecast_round` |
| `line_no` | integer | Required | Stable sequence within parent |
| `budget_line_id` | uuid | Required | FK → [budget_line](../Budgeting/Budget-scenarios.md) |
| `driver_name` | text | Required | Driver name |
| `quantity` | decimal(20,6) | Required | Quantity |
| `unit_cost` | decimal(20,4) | Required | Unit cost |
| `projected` | decimal(20,4) | Required | Projected |

## Dependencies and acceptance checks

- **References** — [budget](../Budgeting/Budget-scenarios.md), [budget_line](../Budgeting/Budget-scenarios.md)
- **M11.04-A** — Four closed months at 40,000 plus eight forecast months of 8,000 give 104,000 projected for the year.
- **M11.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M11.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
