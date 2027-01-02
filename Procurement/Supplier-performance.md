# M21.10 · Supplier performance

[Procurement overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Supplier analyst** — Define receipt cohort. Record the source, business context and supporting details.
- **Procurement manager** — Agree corrective actions. Resolve disputed items with a documented decision.
- **Review queue** — Supplier scorecard and overdue improvements. Show status, owner, affected source and unresolved differences.

## Workflow

1. Define receipt cohort.
2. Measure quality and delivery.
3. Review exclusions.
4. Agree corrective actions.

**Business rule** — Exclude cancelled lines from the eligible population. Keep missing evidence visible.

## V2 activity · UC-M21.10

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Supplier analyst"]) --> S0["Define receipt cohort"]
    S0 --> S1["Measure quality and delivery"]
    S1 --> S2["Review exclusions"]
    S2 --> S3["Agree corrective actions"]
    S3 --> R(["Review outcome M21.10-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `procurement.supplier_review`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Supplier analyst, Procurement manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Supplier analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Procurement manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Procurement service | Apply the authorized outcome once |
| `.reverse` | Procurement manager | Request a linked correction where permitted |
| `.export` | Separately authorized Procurement manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `supplier_review`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, review_no)`.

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
| `review_no` | text | Required | Review no |
| `supplier_profile_id` | uuid | Required | FK → [supplier_profile](../Procurement/Supplier-qualification.md) |
| `period_from` | date | Required | Period from |
| `period_to` | date | Required | Period to |

### `supplier_score`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_review_id, line_no)`.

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
| `supplier_review_id` | uuid | Required | FK → `supplier_review` |
| `line_no` | integer | Required | Stable sequence within parent |
| `criterion` | text | Required | Criterion |
| `numerator` | decimal(20,6) | Required | Numerator |
| `denominator` | decimal(20,6) | Required | Denominator |
| `weight` | decimal(20,10) | Required | Weight |
| `evidence_ref` | text | Required | Evidence ref |

## Dependencies and acceptance checks

- **References** — [supplier_profile](../Procurement/Supplier-qualification.md)
- **M21.10-A** — Of ten eligible receipts, eight were on time and nine passed inspection. Report 80 and 90 percent separately.
- **M21.10-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M21.10-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
