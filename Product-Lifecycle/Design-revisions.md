# M34.02 · Design revisions

[Product-Lifecycle overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Design engineer** — Create design baseline. Record the source, business context and supporting details.
- **Engineering lead** — Release revision. Resolve disputed items with a documented decision.
- **Review queue** — Version history and effective designs. Show status, owner, affected source and unresolved differences.

## Workflow

1. Create design baseline.
2. Attach drawings and specifications.
3. Verify compatibility.
4. Release revision.

**Business rule** — Do not overlap active revisions for the same variant and application. Freeze documents on release.

## V2 activity · UC-M34.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Design engineer"]) --> S0["Create design baseline"]
    S0 --> S1["Attach drawings and specifications"]
    S1 --> S2["Verify compatibility"]
    S2 --> S3["Release revision"]
    S3 --> R(["Review outcome M34.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `product_lifecycle.design_record`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Design engineer, Engineering lead | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Design engineer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Engineering lead | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Product-Lifecycle service | Apply the authorized outcome once |
| `.reverse` | Engineering lead | Request a linked correction where permitted |
| `.export` | Separately authorized Engineering lead | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `design_record`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, design_no)`.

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
| `design_no` | text | Required | Design no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `design_owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `design_version`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, design_record_id, line_no)`.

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
| `design_record_id` | uuid | Required | FK → `design_record` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision_code` | text | Required | Revision code |
| `drawing_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `effective_from` | date | Required | Effective from |
| `effective_to` | date | Optional | Effective to |
| `specification_id` | uuid | Optional | FK → [specification](../Quality/Specifications-and-sampling.md) |
| `application` | text | Required | Product use or market distinguishing active revisions |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md), [specification](../Quality/Specifications-and-sampling.md), [variant](../Master-Data/Products-and-variants.md)
- **M34.02-A** — A draft revision B must not displace released revision A on a production order.
- **M34.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M34.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Product-Lifecycle · Engineering change control](../Product-Lifecycle/Engineering-change-control.md)
