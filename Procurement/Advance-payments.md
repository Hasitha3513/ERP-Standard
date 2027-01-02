# M21.11 · Advance payments

[Procurement overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **AP officer** — Verify terms. Record the source, business context and supporting details.
- **Payment releaser** — Recover excess. Resolve disputed items with a documented decision.
- **Review queue** — Outstanding advances and unrecovered balances. Show status, owner, affected source and unresolved differences.

## Workflow

1. Verify terms.
2. Approve advance.
3. Confirm transfer.
4. Offset matched bills.
5. Recover excess.

**Business rule** — Never clear more than the verified unused advance. Reconcile to actual supplier payment.

## V2 activity · UC-M21.11

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["AP officer"]) --> S0["Verify terms"]
    S0 --> S1["Approve advance"]
    S1 --> S2["Confirm transfer"]
    S2 --> S3["Offset matched bills"]
    S3 --> S4["Recover excess"]
    S4 --> R(["Review outcome M21.11-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `procurement.supplier_advance`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | AP officer, Payment releaser | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | AP officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Payment releaser | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Procurement service | Apply the authorized outcome once |
| `.reverse` | Payment releaser | Request a linked correction where permitted |
| `.export` | Separately authorized Payment releaser | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `supplier_advance`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, advance_no)`.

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
| `advance_no` | text | Required | Advance no |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `approved` | decimal(20,4) | Required | Approved |
| `currency` | text | Required | Currency |
| `payment_ref` | text | Optional | Payment ref |

### `advance_application`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_advance_id, line_no)`.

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
| `supplier_advance_id` | uuid | Required | FK → `supplier_advance` |
| `line_no` | integer | Required | Stable sequence within parent |
| `supplier_bill_id` | uuid | Required | FK → [supplier_bill](../Procurement/Supplier-bills-and-matching.md) |
| `applied` | decimal(20,4) | Required | Applied |
| `applied_on` | date | Required | Applied on |
| `evidence_ref` | text | Required | Evidence ref |

## Dependencies and acceptance checks

- **References** — [purchase_order](../Procurement/Purchase-orders.md), [supplier_bill](../Procurement/Supplier-bills-and-matching.md)
- **M21.11-A** — A 20,000 advance applied to a 50,000 accepted invoice leaves 30,000 due. Duplicate application fails.
- **M21.11-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M21.11-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
