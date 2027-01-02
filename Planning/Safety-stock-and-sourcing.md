# M35.03 · Safety stock and sourcing

[Planning overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Supply planner** — Review lead times. Record the source, business context and supporting details.
- **Inventory manager** — Publish policy. Resolve disputed items with a documented decision.
- **Review queue** — Buffer coverage and surplus suggestions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Review lead times.
2. Choose buffer and replenishment source.
3. Apply order multiples.
4. Publish policy.

**Business rule** — Require one source type per option and avoid adding the same buffer to MRP and reorder logic.

## V2 activity · UC-M35.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Supply planner"]) --> S0["Review lead times"]
    S0 --> S1["Choose buffer and replenishment source"]
    S1 --> S2["Apply order multiples"]
    S2 --> S3["Publish policy"]
    S3 --> R(["Review outcome M35.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `planning.supply_policy`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Supply planner, Inventory manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Supply planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Inventory manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Planning service | Apply the authorized outcome once |
| `.reverse` | Inventory manager | Request a linked correction where permitted |
| `.export` | Separately authorized Inventory manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `supply_policy`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, policy_no)`.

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
| `policy_no` | text | Required | Policy no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `target_level` | decimal(20,6) | Required | Target level |
| `review_days` | integer | Required | Review days |
| `safety_stock` | decimal(20,6) | Required | Approved buffer within the target level |
| `effective_from` | date | Required | First applicable planning date |

### `supply_option`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supply_policy_id, line_no)`.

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
| `supply_policy_id` | uuid | Required | FK → `supply_policy` |
| `line_no` | integer | Required | Stable sequence within parent |
| `supplier_profile_id` | uuid | Optional | FK → [supplier_profile](../Procurement/Supplier-qualification.md) |
| `source_site_id` | uuid | Optional | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `lead_days` | integer | Required | Lead days |
| `minimum_qty` | decimal(20,6) | Required | Minimum qty |
| `pack_qty` | decimal(20,6) | Required | Pack qty |

## Dependencies and acceptance checks

- **References** — [supplier_profile](../Procurement/Supplier-qualification.md), [variant](../Master-Data/Products-and-variants.md), [warehouse](../Warehouse/Sites-zones-and-bins.md)
- **M35.03-A** — A net need of 13 in packs of 6 suggests 18 under full-pack policy. Show the 5-unit excess.
- **M35.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M35.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
