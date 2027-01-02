# M08.11 · Revenue recognition schedules

[Accounts overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Revenue accountant** — Identify obligations. Record the source, business context and supporting details.
- **Controller** — Reconcile. Resolve disputed items with a documented decision.
- **Review queue** — Recognized revenue and remaining obligations. Show status, owner, affected source and unresolved differences.

## Workflow

1. Identify obligations.
2. Allocate reviewed consideration.
3. Verify delivery or elapsed service.
4. Release eligible amount.
5. Reconcile.

**Business rule** — Invoice and cash dates alone do not prove completion. Apply the approved reporting framework and contract terms.

## V2 activity · UC-M08.11

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Revenue accountant"]) --> S0["Identify obligations"]
    S0 --> S1["Allocate reviewed consideration"]
    S1 --> S2["Verify delivery or elapsed service"]
    S2 --> S3["Release eligible amount"]
    S3 --> S4["Reconcile"]
    S4 --> R(["Review outcome M08.11-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `accounts.revenue_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Revenue accountant, Controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Revenue accountant | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Accounts service | Apply the authorized outcome once |
| `.reverse` | Controller | Request a linked correction where permitted |
| `.export` | Separately authorized Controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `revenue_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `source_ref` | text | Required | Scoped source document or external reference |
| `currency` | text | Required | Currency |
| `consideration` | decimal(20,4) | Required | Consideration |
| `policy_ref` | text | Required | Policy ref |

### `performance_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, revenue_plan_id, line_no)`.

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
| `revenue_plan_id` | uuid | Required | FK → `revenue_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `obligation` | text | Required | Obligation |
| `allocation` | decimal(20,4) | Required | Allocation |
| `fulfilled_on` | date | Optional | Fulfilled on |
| `recognized` | decimal(20,4) | Required | Recognized |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [journal](../Accounts/Journals-and-reversals.md)
- **M08.11-A** — Under an approved equal monthly service example, 12,000 over 12 months has 3,000 recognized after three full months.
- **M08.11-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M08.11-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
