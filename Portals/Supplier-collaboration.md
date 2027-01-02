# M37.03 · Supplier collaboration

[Portals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Supplier representative** — Review own purchase order. Record the source, business context and supporting details.
- **Buyer** — Await buyer decision. Resolve disputed items with a documented decision.
- **Review queue** — Supplier acknowledgements and pending exceptions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Review own purchase order.
2. Confirm lines.
3. Propose delivery dates.
4. Submit evidence.
5. Await buyer decision.

**Business rule** — Supplier confirmation cannot change buyer terms, create a warehouse receipt or authorize payment.

## V2 activity · UC-M37.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Supplier representative"]) --> S0["Review own purchase order"]
    S0 --> S1["Confirm lines"]
    S1 --> S2["Propose delivery dates"]
    S2 --> S3["Submit evidence"]
    S3 --> S4["Await buyer decision"]
    S4 --> R(["Review outcome M37.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `portals.supplier_submission`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Supplier representative, Buyer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Supplier representative | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Buyer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Portals service | Apply the authorized outcome once |
| `.reverse` | Buyer | Request a linked correction where permitted |
| `.export` | Separately authorized Buyer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Suppliers may propose changes only to their own assigned orders. Buyers accept changes under procurement controls.

## Database tables and fields

Proposed logical record definitions for future design review.

### `supplier_submission`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, submission_no)`.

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
| `submission_no` | text | Required | Submission no |
| `portal_mandate_id` | uuid | Required | FK → [portal_mandate](../Portals/Delegated-access.md) |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `submitted_at` | timestamptz | Required | Submitted at |

### `supplier_response`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_submission_id, line_no)`.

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
| `supplier_submission_id` | uuid | Required | FK → `supplier_submission` |
| `line_no` | integer | Required | Stable sequence within parent |
| `po_line_id` | uuid | Required | FK → [po_line](../Procurement/Purchase-orders.md) |
| `confirmed` | decimal(20,6) | Required | Confirmed |
| `promised_on` | date | Required | Promised on |
| `invoice_ref` | text | Optional | Invoice ref |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [po_line](../Procurement/Purchase-orders.md), [portal_mandate](../Portals/Delegated-access.md), [purchase_order](../Procurement/Purchase-orders.md)
- **M37.03-A** — Supplier confirms 7 of 10. The remaining 3 are unresolved. Stock remains unchanged.
- **M37.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M37.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
