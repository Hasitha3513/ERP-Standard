# M26.08 · Finite scheduling and sequencing

[Manufacturing overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Production scheduler** — Load released operations. Record the source, business context and supporting details.
- **Production manager** — Replan exceptions. Resolve disputed items with a documented decision.
- **Review queue** — Queue delay and constrained operations. Show status, owner, affected source and unresolved differences.

## Workflow

1. Load released operations.
2. Reserve setup and run time.
3. Respect downtime.
4. Sequence work.
5. Replan exceptions.

**Business rule** — Do not allocate exclusive equipment twice. Preserve already completed work during rescheduling.

## V2 activity · UC-M26.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Production scheduler"]) --> S0["Load released operations"]
    S0 --> S1["Reserve setup and run time"]
    S1 --> S2["Respect downtime"]
    S2 --> S3["Sequence work"]
    S3 --> S4["Replan exceptions"]
    S4 --> R(["Review outcome M26.08-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `manufacturing.production_schedule`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Production scheduler, Production manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Production scheduler | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Production manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Manufacturing service | Apply the authorized outcome once |
| `.reverse` | Production manager | Request a linked correction where permitted |
| `.export` | Separately authorized Production manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `production_schedule`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, schedule_no)`.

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
| `schedule_no` | text | Required | Schedule no |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `revision` | integer | Required | Revision |

### `operation_slot`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, production_schedule_id, line_no)`.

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
| `production_schedule_id` | uuid | Required | FK → `production_schedule` |
| `line_no` | integer | Required | Stable sequence within parent |
| `production_order_id` | uuid | Required | FK → [production_order](../Manufacturing/Work-orders-and-consumption.md) |
| `routing_step_id` | uuid | Required | FK → [routing_step](../Manufacturing/Routing-and-capacity.md) |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `setup_minutes` | integer | Required | Setup minutes |

## Dependencies and acceptance checks

- **References** — [production_order](../Manufacturing/Work-orders-and-consumption.md), [routing_step](../Manufacturing/Routing-and-capacity.md)
- **M26.08-A** — A 480-minute shift loses 60 minutes to service. Two 200-minute jobs plus 30 setup minutes exceed capacity by ten.
- **M26.08-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M26.08-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
