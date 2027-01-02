# M39.04 · Benefits review

[Strategy overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Benefits analyst** — Capture actual result. Record the source, business context and supporting details.
- **Independent reviewer** — Schedule follow-up. Resolve disputed items with a documented decision.
- **Review queue** — Verified benefits versus forecast. Show status, owner, affected source and unresolved differences.

## Workflow

1. Capture actual result.
2. Validate evidence.
3. Allocate contribution.
4. Review lessons.
5. Schedule follow-up.

**Business rule** — Attribution across contributing projects must not exceed the verified result.

## V2 activity · UC-M39.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Benefits analyst"]) --> S0["Capture actual result"]
    S0 --> S1["Validate evidence"]
    S1 --> S2["Allocate contribution"]
    S2 --> S3["Review lessons"]
    S3 --> S4["Schedule follow-up"]
    S4 --> R(["Review outcome M39.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `strategy.benefit_review`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Benefits analyst, Independent reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Benefits analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Independent reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Strategy service | Apply the authorized outcome once |
| `.reverse` | Independent reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Independent reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `benefit_review`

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
| `objective_target_id` | uuid | Required | FK → [objective_target](../Strategy/Objectives-and-targets.md) |
| `measured_on` | date | Required | Measured on |
| `observed` | decimal(20,6) | Required | Observed |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |

### `benefit_share`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, benefit_review_id, line_no)`.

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
| `benefit_review_id` | uuid | Required | FK → `benefit_review` |
| `line_no` | integer | Required | Stable sequence within parent |
| `project_id` | uuid | Required | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `share` | decimal(20,10) | Required | Share |
| `verified_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md), [objective_target](../Strategy/Objectives-and-targets.md), [project](../Projects/Estimates-and-BOQ.md)
- **M39.04-A** — Two teams claim one 100,000 saving. Shares of 60 and 40 percent allocate 60,000 and 40,000 exactly once.
- **M39.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M39.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
