# M18.08 · Commissions and rebates

[Sales overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Sales analyst** — Select eligible sale or collection. Record the source, business context and supporting details.
- **Finance reviewer** — Reconcile payout. Resolve disputed items with a documented decision.
- **Review queue** — Rebate liability and commission clawbacks. Show status, owner, affected source and unresolved differences.

## Workflow

1. Select eligible sale or collection.
2. Apply thresholds.
3. Deduct linked returns.
4. Authorize settlement.
5. Reconcile payout.

**Business rule** — Keep employee commission and customer rebates separate. Send approved employee components to Payroll once.

## V2 activity · UC-M18.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Sales analyst"]) --> S0["Select eligible sale or collection"]
    S0 --> S1["Apply thresholds"]
    S1 --> S2["Deduct linked returns"]
    S2 --> S3["Authorize settlement"]
    S3 --> S4["Reconcile payout"]
    S4 --> R(["Review outcome M18.08-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `sales.incentive_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Sales analyst, Finance reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Sales analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Finance reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Sales service | Apply the authorized outcome once |
| `.reverse` | Finance reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Finance reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `incentive_plan`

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
| `kind` | text | Required | Kind |
| `eligibility_basis` | text | Required | Eligibility basis |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

### `incentive_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, incentive_plan_id, line_no)`.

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
| `incentive_plan_id` | uuid | Required | FK → `incentive_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `invoice_line_id` | uuid | Required | FK → [invoice_line](../Sales/Customer-invoicing.md) |
| `beneficiary_ref` | text | Required | Beneficiary ref |
| `base` | decimal(20,4) | Required | Base |
| `rate` | decimal(20,10) | Required | Rate |
| `accrual` | decimal(20,4) | Required | Accrual |
| `reversal` | decimal(20,4) | Required | Reversal |

## Dependencies and acceptance checks

- **References** — [invoice_line](../Sales/Customer-invoicing.md)
- **M18.08-A** — A five percent example on 10,000 less 2,000 eligible returns yields 400 before any other adjustments.
- **M18.08-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M18.08-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
