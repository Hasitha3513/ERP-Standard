# M22.08 · Consignment ownership

[Inventory overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Stock controller** — Register owner. Record the source, business context and supporting details.
- **Cost accountant** — Reconcile owner statement. Resolve disputed items with a documented decision.
- **Review queue** — Stock by owner and consumption awaiting settlement. Show status, owner, affected source and unresolved differences.

## Workflow

1. Register owner.
2. Receive into segregated stock.
3. Record consumption or return.
4. Reconcile owner statement.

**Business rule** — Physical possession does not automatically mean company ownership. Determine settlement event from agreement.

## V2 activity · UC-M22.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Stock controller"]) --> S0["Register owner"]
    S0 --> S1["Receive into segregated stock"]
    S1 --> S2["Record consumption or return"]
    S2 --> S3["Reconcile owner statement"]
    S3 --> R(["Review outcome M22.08-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `inventory.consignment`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Stock controller, Cost accountant | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Stock controller | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Cost accountant | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Inventory service | Apply the authorized outcome once |
| `.reverse` | Cost accountant | Request a linked correction where permitted |
| `.export` | Separately authorized Cost accountant | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `consignment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, agreement_no)`.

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
| `agreement_no` | text | Required | Agreement no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `owner_kind` | text | Required | Owner kind |
| `starts` | date | Required | Starts |

### `consignment_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, consignment_id, line_no)`.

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
| `consignment_id` | uuid | Required | FK → `consignment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `movement_type` | text | Required | Movement type |
| `source_ref` | text | Required | Scoped source document or external reference |

## Dependencies and acceptance checks

- **References** — [lot](../Inventory/Lots-serials-and-expiry.md), [party](../Master-Data/Parties-and-addresses.md), [variant](../Master-Data/Products-and-variants.md), [warehouse](../Warehouse/Sites-zones-and-bins.md)
- **M22.08-A** — Receive 100 supplier-owned units and consume 25. Seventy-five remain supplier-owned under use-based transfer.
- **M22.08-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M22.08-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
