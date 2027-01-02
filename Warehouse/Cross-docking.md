# M23.07 · Cross docking

[Warehouse overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Dock planner** — Match inbound goods to waiting orders. Record the source, business context and supporting details.
- **Warehouse supervisor** — Confirm dispatch. Resolve disputed items with a documented decision.
- **Review queue** — Cross-docked units and missed departures. Show status, owner, affected source and unresolved differences.

## Workflow

1. Match inbound goods to waiting orders.
2. Check inspection release.
3. Scan direct staging.
4. Confirm dispatch.

**Business rule** — Bypassing storage does not bypass receipt, quality or issue controls.

## V2 activity · UC-M23.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Dock planner"]) --> S0["Match inbound goods to waiting orders"]
    S0 --> S1["Check inspection release"]
    S1 --> S2["Scan direct staging"]
    S2 --> S3["Confirm dispatch"]
    S3 --> R(["Review outcome M23.07-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `warehouse.cross_dock`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Dock planner, Warehouse supervisor | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Dock planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Warehouse supervisor | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Warehouse service | Apply the authorized outcome once |
| `.reverse` | Warehouse supervisor | Request a linked correction where permitted |
| `.export` | Separately authorized Warehouse supervisor | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `cross_dock`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, task_no)`.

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
| `task_no` | text | Required | Task no |
| `goods_receipt_id` | uuid | Required | FK → [goods_receipt](../Procurement/Goods-receipts.md) |
| `fulfilment_id` | uuid | Required | FK → [fulfilment](../Sales/Fulfilment-and-delivery.md) |
| `cutoff` | timestamptz | Required | Cutoff |

### `dock_link`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cross_dock_id, line_no)`.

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
| `cross_dock_id` | uuid | Required | FK → `cross_dock` |
| `line_no` | integer | Required | Stable sequence within parent |
| `grn_line_id` | uuid | Required | FK → [grn_line](../Procurement/Goods-receipts.md) |
| `fulfilment_line_id` | uuid | Required | FK → [fulfilment_line](../Sales/Fulfilment-and-delivery.md) |
| `allocated` | decimal(20,6) | Required | Allocated |
| `scanned` | decimal(20,6) | Required | Scanned |

## Dependencies and acceptance checks

- **References** — [fulfilment](../Sales/Fulfilment-and-delivery.md), [fulfilment_line](../Sales/Fulfilment-and-delivery.md), [goods_receipt](../Procurement/Goods-receipts.md), [grn_line](../Procurement/Goods-receipts.md)
- **M23.07-A** — Receive twenty, stage twelve directly and put away eight. Site balance after shipment equals eight.
- **M23.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M23.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
