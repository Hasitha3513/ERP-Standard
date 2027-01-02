# M32.05 · Data lineage and quality

[Reporting overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **BI analyst** — Map sources and transformations. Record the source, business context and supporting details.
- **Data owner** — Publish validated version. Resolve disputed items with a documented decision.
- **Review queue** — Failed data checks and source dependencies. Show status, owner, affected source and unresolved differences.

## Workflow

1. Map sources and transformations.
2. Compare totals and freshness.
3. Quarantine failed refresh.
4. Publish validated version.

**Business rule** — A failed check must not overwrite the last known complete report. Display age and affected filters.

## V2 activity · UC-M32.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["BI analyst"]) --> S0["Map sources and transformations"]
    S0 --> S1["Compare totals and freshness"]
    S1 --> S2["Quarantine failed refresh"]
    S2 --> S3["Publish validated version"]
    S3 --> R(["Review outcome M32.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `reporting.lineage_review`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | BI analyst, Data owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | BI analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Data owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Reporting service | Apply the authorized outcome once |
| `.reverse` | Data owner | Request a linked correction where permitted |
| `.export` | Separately authorized Data owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `lineage_review`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, review_no)`.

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
| `review_no` | text | Required | Review no |
| `metric_id` | uuid | Required | FK → [metric](../Reporting/Metrics-and-models.md) |
| `cutoff` | timestamptz | Required | Cutoff |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `lineage_check`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, lineage_review_id, line_no)`.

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
| `lineage_review_id` | uuid | Required | FK → `lineage_review` |
| `line_no` | integer | Required | Stable sequence within parent |
| `source_ref` | text | Required | Scoped source document or external reference |
| `expected` | decimal(20,6) | Required | Expected |
| `observed` | decimal(20,6) | Required | Observed |
| `tolerance` | decimal(20,6) | Required | Tolerance |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [metric](../Reporting/Metrics-and-models.md)
- **M32.05-A** — A join turns 100 orders into 120 rows. Verify the intended grain before publishing any count.
- **M32.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M32.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
