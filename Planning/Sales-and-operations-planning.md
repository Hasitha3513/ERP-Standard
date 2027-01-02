# M35.02 · Sales and operations planning

[Planning overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Supply planner** — Consume forecast with firm orders. Record the source, business context and supporting details.
- **Operations director** — Agree constrained plan. Resolve disputed items with a documented decision.
- **Review queue** — Demand and capacity gap by family. Show status, owner, affected source and unresolved differences.

## Workflow

1. Consume forecast with firm orders.
2. Compare feasible supply.
3. Evaluate overtime and purchasing.
4. Agree constrained plan.

**Business rule** — Keep approved supply distinct from unconstrained demand and financial targets.

## V2 activity · UC-M35.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Supply planner"]) --> S0["Consume forecast with firm orders"]
    S0 --> S1["Compare feasible supply"]
    S1 --> S2["Evaluate overtime and purchasing"]
    S2 --> S3["Agree constrained plan"]
    S3 --> R(["Review outcome M35.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `planning.planning_cycle`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Supply planner, Operations director | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Supply planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Operations director | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Planning service | Apply the authorized outcome once |
| `.reverse` | Operations director | Request a linked correction where permitted |
| `.export` | Separately authorized Operations director | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `planning_cycle`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cycle_no)`.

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
| `cycle_no` | text | Required | Cycle no |
| `demand_plan_id` | uuid | Required | FK → [demand_plan](../Planning/Demand-forecasts.md) |
| `cutoff` | timestamptz | Required | Cutoff |
| `revision` | integer | Required | Revision |

### `planning_gap`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, planning_cycle_id, line_no)`.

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
| `planning_cycle_id` | uuid | Required | FK → `planning_cycle` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `period_start` | date | Required | Period start |
| `demand` | decimal(20,6) | Required | Demand |
| `feasible` | decimal(20,6) | Required | Feasible |
| `gap` | decimal(20,6) | Required | Gap |
| `decision` | text | Required | Decision |

## Dependencies and acceptance checks

- **References** — [demand_plan](../Planning/Demand-forecasts.md), [variant](../Master-Data/Products-and-variants.md)
- **M35.02-A** — Demand 115 and capacity 90 leaves 25 unresolved. A verbal proposal for 10 extra units cannot alter approved supply.
- **M35.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M35.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
