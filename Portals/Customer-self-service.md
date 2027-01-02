# M37.02 · Customer self-service

[Portals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Customer contact** — Open own order. Record the source, business context and supporting details.
- **Account owner** — Review response. Resolve disputed items with a documented decision.
- **Review queue** — Customer response time and open disputes. Show status, owner, affected source and unresolved differences.

## Workflow

1. Open own order.
2. View released invoices and tracking.
3. Raise dispute or return.
4. Review response.

**Business rule** — Expose only released customer-facing evidence. Exclude cost, other parties and internal case notes.

## V2 activity · UC-M37.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Customer contact"]) --> S0["Open own order"]
    S0 --> S1["View released invoices and tracking"]
    S1 --> S2["Raise dispute or return"]
    S2 --> S3["Review response"]
    S3 --> R(["Review outcome M37.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `portals.customer_request`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Customer contact, Account owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Customer contact | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Account owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Portals service | Apply the authorized outcome once |
| `.reverse` | Account owner | Request a linked correction where permitted |
| `.export` | Separately authorized Account owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Only the represented party may read published replies. The account owner retains exclusive publication rights. Separate field access is required for `customer_reply.public_message`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `customer_request`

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
| `portal_mandate_id` | uuid | Required | FK → [portal_mandate](../Portals/Delegated-access.md) |
| `sales_order_id` | uuid | Optional | FK → [sales_order](../Sales/Orders-and-backorders.md) |
| `topic` | text | Required | Topic |
| `submitted_at` | timestamptz | Required | Submitted at |

### `customer_reply`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, customer_request_id, line_no)`.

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
| `customer_request_id` | uuid | Required | FK → `customer_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `replied_at` | timestamptz | Required | Replied at |
| `author_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `public_message` | text | Required | Public message · Restricted |
| `document_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md), [portal_mandate](../Portals/Delegated-access.md), [sales_order](../Sales/Orders-and-backorders.md)
- **M37.02-A** — A contact linked to two delivery sites but authorized for one sees only orders in the approved scope.
- **M37.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M37.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
