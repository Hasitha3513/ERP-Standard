# M17.05 · Territories and quotas

[CRM overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Sales planner** — Group accounts. Record the source, business context and supporting details.
- **Sales director** — Review attainment. Resolve disputed items with a documented decision.
- **Review queue** — Quota attainment and unassigned accounts. Show status, owner, affected source and unresolved differences.

## Workflow

1. Group accounts.
2. Assign coverage.
3. Agree quotas.
4. Resolve shared accounts.
5. Review attainment.

**Business rule** — Ownership changes must not rewrite historical attribution without reviewed corrections.

## V2 activity · UC-M17.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Sales planner"]) --> S0["Group accounts"]
    S0 --> S1["Assign coverage"]
    S1 --> S2["Agree quotas"]
    S2 --> S3["Resolve shared accounts"]
    S3 --> S4["Review attainment"]
    S4 --> R(["Review outcome M17.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `crm.territory`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Sales planner, Sales director | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Sales planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Sales director | Independent of preparer. Record reason and revision |
| `.execute` | Scoped CRM service | Apply the authorized outcome once |
| `.reverse` | Sales director | Request a linked correction where permitted |
| `.export` | Separately authorized Sales director | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `territory`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, territory_code)`.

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
| `territory_code` | text | Required | Territory code |
| `name` | text | Required | Name |
| `manager_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts` | date | Required | Starts |

### `quota_assignment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, territory_id, line_no)`.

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
| `territory_id` | uuid | Required | FK → `territory` |
| `line_no` | integer | Required | Stable sequence within parent |
| `membership_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `period_start` | date | Required | Period start |
| `period_end` | date | Required | Period end |
| `target` | decimal(20,4) | Required | Target |
| `share` | decimal(20,10) | Required | Share |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md)
- **M17.05-A** — One 50,000 deal credited 60 and 40 percent yields 30,000 and 20,000 across the two representatives.
- **M17.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M17.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
