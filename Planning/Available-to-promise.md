# M35.04 · Available to promise

[Planning overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Order planner** — Check free units. Record the source, business context and supporting details.
- **Sales manager** — Reserve capacity. Resolve disputed items with a documented decision.
- **Review queue** — Promised dates and at-risk commitments. Show status, owner, affected source and unresolved differences.

## Workflow

1. Check free units.
2. Inspect firm inbound dates.
3. Offer split dates.
4. Confirm customer choice.
5. Reserve capacity.

**Business rule** — Count an inbound quantity only once across competing promises. Estimates cannot become firm without confirmation.

## V2 activity · UC-M35.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Order planner"]) --> S0["Check free units"]
    S0 --> S1["Inspect firm inbound dates"]
    S1 --> S2["Offer split dates"]
    S2 --> S3["Confirm customer choice"]
    S3 --> S4["Reserve capacity"]
    S4 --> R(["Review outcome M35.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `planning.promise_request`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Order planner, Sales manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Order planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Sales manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Planning service | Apply the authorized outcome once |
| `.reverse` | Sales manager | Request a linked correction where permitted |
| `.export` | Separately authorized Sales manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `promise_request`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, request_no)`.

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
| `request_no` | text | Required | Request no |
| `sales_line_id` | uuid | Required | FK → [sales_line](../Sales/Orders-and-backorders.md) |
| `requested_on` | date | Required | Requested on |
| `quantity` | decimal(20,6) | Required | Quantity |

### `promise_slice`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, promise_request_id, line_no)`.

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
| `promise_request_id` | uuid | Required | FK → `promise_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `available_on` | date | Required | Available on |
| `promised` | decimal(20,6) | Required | Promised |
| `supply_ref` | text | Required | Supply ref |
| `firm` | boolean | Required | Firm |
| `confirmed_at` | timestamptz | Optional | Confirmation time for a firm slice |

## Dependencies and acceptance checks

- **References** — [sales_line](../Sales/Orders-and-backorders.md), [warehouse](../Warehouse/Sites-zones-and-bins.md)
- **M35.04-A** — Five free units and three due Friday support eight by Friday. A second order cannot reuse those three.
- **M35.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M35.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
