# M39.02 · Investment proposals

[Strategy overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Business sponsor** — Define business case. Record the source, business context and supporting details.
- **Investment committee** — Decide funding route. Resolve disputed items with a documented decision.
- **Review queue** — Proposal pipeline and funding gap. Show status, owner, affected source and unresolved differences.

## Workflow

1. Define business case.
2. Compare alternatives and inaction.
3. Challenge assumptions.
4. Decide funding route.

**Business rule** — Record assumptions and dependencies. Proposal approval alone cannot increase spending authority.

## V2 activity · UC-M39.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Business sponsor"]) --> S0["Define business case"]
    S0 --> S1["Compare alternatives and inaction"]
    S1 --> S2["Challenge assumptions"]
    S2 --> S3["Decide funding route"]
    S3 --> R(["Review outcome M39.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `strategy.investment`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Business sponsor, Investment committee | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Business sponsor | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Investment committee | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Strategy service | Apply the authorized outcome once |
| `.reverse` | Investment committee | Request a linked correction where permitted |
| `.export` | Separately authorized Investment committee | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `investment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, proposal_no)`.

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
| `proposal_no` | text | Required | Proposal no |
| `objective_id` | uuid | Required | FK → [objective](../Strategy/Objectives-and-targets.md) |
| `sponsor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `requested` | decimal(20,4) | Required | Requested |
| `decision_due` | date | Required | Decision due |

### `investment_option`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, investment_id, line_no)`.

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
| `investment_id` | uuid | Required | FK → `investment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `name` | text | Required | Name |
| `initial_cost` | decimal(20,4) | Required | Initial cost |
| `recurring_cost` | decimal(20,4) | Required | Recurring cost |
| `benefit` | decimal(20,4) | Required | Benefit |
| `risk_note` | text | Required | Risk note |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [objective](../Strategy/Objectives-and-targets.md)
- **M39.02-A** — A project approved in principle still fails budget release when no funds are allocated.
- **M39.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M39.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Strategy · Portfolio selection](../Strategy/Portfolio-selection.md)
