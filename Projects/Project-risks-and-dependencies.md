# M28.06 · Project risks and dependencies

[Projects overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Project planner** — Register risk. Record the source, business context and supporting details.
- **Project manager** — Close with evidence. Resolve disputed items with a documented decision.
- **Review queue** — Open exposure and mitigation deadlines. Show status, owner, affected source and unresolved differences.

## Workflow

1. Register risk.
2. Quantify exposure.
3. Assign mitigation.
4. Review milestone consequences.
5. Close with evidence.

**Business rule** — A risk estimate is not authority to increase the approved contract.

## V2 activity · UC-M28.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Project planner"]) --> S0["Register risk"]
    S0 --> S1["Quantify exposure"]
    S1 --> S2["Assign mitigation"]
    S2 --> S3["Review milestone consequences"]
    S3 --> S4["Close with evidence"]
    S4 --> R(["Review outcome M28.06-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `projects.project_risk`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Project planner, Project manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Project planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Project manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Projects service | Apply the authorized outcome once |
| `.reverse` | Project manager | Request a linked correction where permitted |
| `.export` | Separately authorized Project manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `project_risk`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, risk_no)`.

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
| `risk_no` | text | Required | Risk no |
| `project_id` | uuid | Required | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `probability` | decimal(20,10) | Required | Probability |
| `impact` | decimal(20,4) | Required | Impact |

### `mitigation_step`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_risk_id, line_no)`.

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
| `project_risk_id` | uuid | Required | FK → `project_risk` |
| `line_no` | integer | Required | Stable sequence within parent |
| `project_task_id` | uuid | Required | FK → [project_task](../Projects/Work-breakdown-and-resources.md) |
| `due` | date | Required | Due |
| `response` | text | Required | Response |
| `contingency` | decimal(20,4) | Required | Contingency |
| `verified` | boolean | Required | Verified |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [project](../Projects/Estimates-and-BOQ.md), [project_task](../Projects/Work-breakdown-and-resources.md)
- **M28.06-A** — A 20 percent example risk of 50,000 produces 10,000 expected exposure. It does not change certified work.
- **M28.06-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M28.06-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
