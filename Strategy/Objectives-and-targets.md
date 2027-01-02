# M39.01 · Objectives and targets

[Strategy overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Strategy analyst** — Define outcome. Record the source, business context and supporting details.
- **Executive sponsor** — Review progress. Resolve disputed items with a documented decision.
- **Review queue** — Target attainment and overdue reviews. Show status, owner, affected source and unresolved differences.

## Workflow

1. Define outcome.
2. Agree baseline and measure.
3. Assign target.
4. Review progress.

**Business rule** — A metric revision must preserve the baseline definition or disclose the break in comparability.

## V2 activity · UC-M39.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Strategy analyst"]) --> S0["Define outcome"]
    S0 --> S1["Agree baseline and measure"]
    S1 --> S2["Assign target"]
    S2 --> S3["Review progress"]
    S3 --> R(["Review outcome M39.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `strategy.objective`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Strategy analyst, Executive sponsor | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Strategy analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Executive sponsor | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Strategy service | Apply the authorized outcome once |
| `.reverse` | Executive sponsor | Request a linked correction where permitted |
| `.export` | Separately authorized Executive sponsor | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `objective`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, objective_no)`.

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
| `objective_no` | text | Required | Objective no |
| `sponsor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `outcome` | text | Required | Outcome |
| `horizon_end` | date | Required | Horizon end |

### `objective_target`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, objective_id, line_no)`.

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
| `objective_id` | uuid | Required | FK → `objective` |
| `line_no` | integer | Required | Stable sequence within parent |
| `metric_id` | uuid | Required | FK → [metric](../Reporting/Metrics-and-models.md) |
| `baseline` | decimal(20,6) | Required | Baseline |
| `target` | decimal(20,6) | Required | Target |
| `review_on` | date | Required | Review on |
| `direction` | text | Required | Direction |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [metric](../Reporting/Metrics-and-models.md)
- **M39.01-A** — A target to reduce turnaround from ten days to eight is missed at nine even if more cases were handled.
- **M39.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M39.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Strategy · Benefits review](../Strategy/Benefits-review.md) · [Strategy · Investment proposals](../Strategy/Investment-proposals.md)
