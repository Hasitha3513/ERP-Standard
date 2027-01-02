# M39.03 · Portfolio selection

[Strategy overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Portfolio planner** — Score initiatives. Record the source, business context and supporting details.
- **Steering committee** — Reassess changes. Resolve disputed items with a documented decision.
- **Review queue** — Selected initiatives and capacity conflicts. Show status, owner, affected source and unresolved differences.

## Workflow

1. Score initiatives.
2. Resolve dependencies.
3. Check funding and capacity.
4. Approve sequence.
5. Reassess changes.

**Business rule** — Do not allocate above the authorized envelope or start a dependent project before prerequisites are met.

## V2 activity · UC-M39.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Portfolio planner"]) --> S0["Score initiatives"]
    S0 --> S1["Resolve dependencies"]
    S1 --> S2["Check funding and capacity"]
    S2 --> S3["Approve sequence"]
    S3 --> S4["Reassess changes"]
    S4 --> R(["Review outcome M39.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `strategy.portfolio`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Portfolio planner, Steering committee | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Portfolio planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Steering committee | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Strategy service | Apply the authorized outcome once |
| `.reverse` | Steering committee | Request a linked correction where permitted |
| `.export` | Separately authorized Steering committee | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `portfolio`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, portfolio_no)`.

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
| `portfolio_no` | text | Required | Portfolio no |
| `planning_year` | integer | Required | Planning year |
| `approved_ceiling` | decimal(20,4) | Required | Approved ceiling |

### `portfolio_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, portfolio_id, line_no)`.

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
| `portfolio_id` | uuid | Required | FK → `portfolio` |
| `line_no` | integer | Required | Stable sequence within parent |
| `investment_id` | uuid | Required | FK → [investment](../Strategy/Investment-proposals.md) |
| `priority` | integer | Required | Priority |
| `allocation` | decimal(20,4) | Required | Allocation |
| `project_id` | uuid | Optional | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `dependency_ref` | text | Optional | Dependency ref |
| `budget_id` | uuid | Optional | FK → [budget](../Budgeting/Budget-scenarios.md) |

## Dependencies and acceptance checks

- **References** — [investment](../Strategy/Investment-proposals.md), [project](../Projects/Estimates-and-BOQ.md)
- **M39.03-A** — With 100,000 available two requests for 70,000 each require a documented deferral or scope change.
- **M39.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M39.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
