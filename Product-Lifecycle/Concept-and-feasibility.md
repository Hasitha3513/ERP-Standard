# M34.01 · Concept and feasibility

[Product-Lifecycle overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Product analyst** — Capture customer need. Record the source, business context and supporting details.
- **Product manager** — Decide whether to proceed. Resolve disputed items with a documented decision.
- **Review queue** — Concept funnel and unresolved assumptions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Capture customer need.
2. Estimate demand and margin.
3. Run prototype trial.
4. Decide whether to proceed.

**Business rule** — Keep rejected concepts searchable without creating saleable SKUs.

## V2 activity · UC-M34.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Product analyst"]) --> S0["Capture customer need"]
    S0 --> S1["Estimate demand and margin"]
    S1 --> S2["Run prototype trial"]
    S2 --> S3["Decide whether to proceed"]
    S3 --> R(["Review outcome M34.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `product_lifecycle.concept`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Product analyst, Product manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Product analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Product manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Product-Lifecycle service | Apply the authorized outcome once |
| `.reverse` | Product manager | Request a linked correction where permitted |
| `.export` | Separately authorized Product manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `concept`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, concept_no)`.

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
| `concept_no` | text | Required | Concept no |
| `sponsor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `market` | text | Required | Market |
| `target_cost` | decimal(20,4) | Required | Target cost |

### `concept_trial`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, concept_id, line_no)`.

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
| `concept_id` | uuid | Required | FK → `concept` |
| `line_no` | integer | Required | Stable sequence within parent |
| `hypothesis` | text | Required | Hypothesis |
| `sample_size` | integer | Required | Sample size |
| `result` | text | Required | Result |
| `recommendation` | text | Required | Recommendation |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md)
- **M34.01-A** — Two trials use different customer groups. Preserve both sample sizes and select one supported recommendation.
- **M34.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M34.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
