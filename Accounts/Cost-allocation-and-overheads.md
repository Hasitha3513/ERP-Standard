# M08.12 · Cost allocation and overheads

[Accounts overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Cost accountant** — Identify indirect pool. Record the source, business context and supporting details.
- **Controller** — Reconcile to source. Resolve disputed items with a documented decision.
- **Review queue** — Allocation basis and residual variance. Show status, owner, affected source and unresolved differences.

## Workflow

1. Identify indirect pool.
2. Verify driver.
3. Preview shares.
4. Distribute residual.
5. Reconcile to source.

**Business rule** — Prevent circular redistribution. A zero total driver requires a new approved basis.

## V2 activity · UC-M08.12

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cost accountant"]) --> S0["Identify indirect pool"]
    S0 --> S1["Verify driver"]
    S1 --> S2["Preview shares"]
    S2 --> S3["Distribute residual"]
    S3 --> S4["Reconcile to source"]
    S4 --> R(["Review outcome M08.12-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `accounts.allocation_run`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Cost accountant, Controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Cost accountant | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Accounts service | Apply the authorized outcome once |
| `.reverse` | Controller | Request a linked correction where permitted |
| `.export` | Separately authorized Controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `allocation_run`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, run_no)`.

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
| `run_no` | text | Required | Run no |
| `fiscal_period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `gl_account_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |
| `pool_amount` | decimal(20,4) | Required | Pool amount |

### `allocation_share`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, allocation_run_id, line_no)`.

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
| `allocation_run_id` | uuid | Required | FK → `allocation_run` |
| `line_no` | integer | Required | Stable sequence within parent |
| `cost_centre_id` | uuid | Required | FK → [cost_centre](../Master-Data/Cost-centres.md) |
| `driver_units` | decimal(20,6) | Required | Driver units |
| `allocated` | decimal(20,4) | Required | Allocated |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [cost_centre](../Master-Data/Cost-centres.md), [fiscal_period](../Accounts/Period-close-and-statements.md), [gl_account](../Accounts/Chart-of-accounts.md), [journal](../Accounts/Journals-and-reversals.md)
- **M08.12-A** — A 60,000 pool split by 100 and 200 hours allocates 20,000 and 40,000 without creating another expense.
- **M08.12-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M08.12-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
