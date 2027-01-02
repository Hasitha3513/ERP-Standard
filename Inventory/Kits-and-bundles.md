# M22.09 · Kits and bundles

[Inventory overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Product planner** — Define sellable bundle. Record the source, business context and supporting details.
- **Stock controller** — Process component returns. Resolve disputed items with a documented decision.
- **Review queue** — Buildable quantity and limiting components. Show status, owner, affected source and unresolved differences.

## Workflow

1. Define sellable bundle.
2. Check component availability.
3. Assemble or explode on sale.
4. Process component returns.

**Business rule** — Choose one stock deduction method per kit. Prohibit circular bundles.

## V2 activity · UC-M22.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Product planner"]) --> S0["Define sellable bundle"]
    S0 --> S1["Check component availability"]
    S1 --> S2["Assemble or explode on sale"]
    S2 --> S3["Process component returns"]
    S3 --> R(["Review outcome M22.09-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `inventory.kit_definition`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Product planner, Stock controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Product planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Stock controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Inventory service | Apply the authorized outcome once |
| `.reverse` | Stock controller | Request a linked correction where permitted |
| `.export` | Separately authorized Stock controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `kit_definition`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, kit_no)`.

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
| `kit_no` | text | Required | Kit no |
| `parent_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `starts` | date | Required | Starts |
| `stock_mode` | text | Required | Stock mode |

### `kit_component`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, kit_definition_id, line_no)`.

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
| `kit_definition_id` | uuid | Required | FK → `kit_definition` |
| `line_no` | integer | Required | Stable sequence within parent |
| `component_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `required` | decimal(20,6) | Required | Required |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |

## Dependencies and acceptance checks

- **References** — [unit](../Master-Data/Units-and-conversions.md), [variant](../Master-Data/Products-and-variants.md)
- **M22.09-A** — Five units of A and nine of B with one A and two B per kit support four kits.
- **M22.09-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M22.09-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
