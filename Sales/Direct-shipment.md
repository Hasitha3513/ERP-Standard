# M18.09 · Direct shipment

[Sales overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Order coordinator** — Link customer demand to supplier order. Record the source, business context and supporting details.
- **Fulfilment manager** — Match billing evidence. Resolve disputed items with a documented decision.
- **Review queue** — Direct orders awaiting customer evidence. Show status, owner, affected source and unresolved differences.

## Workflow

1. Link customer demand to supplier order.
2. Confirm direct destination.
3. Verify acceptance.
4. Match billing evidence.

**Business rule** — Do not create a fictitious local warehouse receipt. Review ownership and cost recognition under contract.

## V2 activity · UC-M18.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Order coordinator"]) --> S0["Link customer demand to supplier order"]
    S0 --> S1["Confirm direct destination"]
    S1 --> S2["Verify acceptance"]
    S2 --> S3["Match billing evidence"]
    S3 --> R(["Review outcome M18.09-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `sales.direct_order`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Order coordinator, Fulfilment manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Order coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Fulfilment manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Sales service | Apply the authorized outcome once |
| `.reverse` | Fulfilment manager | Request a linked correction where permitted |
| `.export` | Separately authorized Fulfilment manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `direct_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, direct_no)`.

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
| `direct_no` | text | Required | Direct no |
| `sales_order_id` | uuid | Required | FK → [sales_order](../Sales/Orders-and-backorders.md) |
| `purchase_order_id` | uuid | Required | FK → [purchase_order](../Procurement/Purchase-orders.md) |
| `ship_to_id` | uuid | Required | FK → [party_address](../Master-Data/Parties-and-addresses.md) |

### `direct_delivery`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, direct_order_id, line_no)`.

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
| `direct_order_id` | uuid | Required | FK → `direct_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `sales_line_id` | uuid | Required | FK → [sales_line](../Sales/Orders-and-backorders.md) |
| `po_line_id` | uuid | Required | FK → [po_line](../Procurement/Purchase-orders.md) |
| `accepted` | decimal(20,6) | Required | Accepted |
| `delivered_on` | date | Required | Delivered on |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [party_address](../Master-Data/Parties-and-addresses.md), [po_line](../Procurement/Purchase-orders.md), [purchase_order](../Procurement/Purchase-orders.md), [sales_line](../Sales/Orders-and-backorders.md), [sales_order](../Sales/Orders-and-backorders.md)
- **M18.09-A** — A supplier ships ten directly and nine are accepted. Keep one exception and leave warehouse quantities unchanged.
- **M18.09-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M18.09-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
