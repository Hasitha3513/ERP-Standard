# M34.04 · Launch and retirement

[Product-Lifecycle overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Product manager** — Select markets and channels. Record the source, business context and supporting details.
- **Commercial director** — Review residual commitments. Resolve disputed items with a documented decision.
- **Review queue** — Launch blockers and residual stock. Show status, owner, affected source and unresolved differences.

## Workflow

1. Select markets and channels.
2. Check price, quality and supply.
3. Publish launch or phase-out.
4. Review residual commitments.

**Business rule** — Retirement stops new sales on the agreed date while preserving returns, service and document history.

## V2 activity · UC-M34.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Product manager"]) --> S0["Select markets and channels"]
    S0 --> S1["Check price, quality and supply"]
    S1 --> S2["Publish launch or phase-out"]
    S2 --> S3["Review residual commitments"]
    S3 --> R(["Review outcome M34.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `product_lifecycle.product_transition`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Product manager, Commercial director | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Product manager | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Commercial director | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Product-Lifecycle service | Apply the authorized outcome once |
| `.reverse` | Commercial director | Request a linked correction where permitted |
| `.export` | Separately authorized Commercial director | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `product_transition`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, transition_no)`.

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
| `transition_no` | text | Required | Transition no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `kind` | text | Required | Kind |
| `effective_on` | date | Required | Effective on |
| `replacement_id` | uuid | Optional | FK → [variant](../Master-Data/Products-and-variants.md) |

### `transition_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, product_transition_id, line_no)`.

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
| `product_transition_id` | uuid | Required | FK → `product_transition` |
| `line_no` | integer | Required | Stable sequence within parent |
| `channel` | text | Required | Channel |
| `criterion` | text | Required | Criterion |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `decision` | text | Required | Decision |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [variant](../Master-Data/Products-and-variants.md)
- **M34.04-A** — Retire an item with a live warranty. Refuse a fresh quote but accept an eligible service request.
- **M34.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M34.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
