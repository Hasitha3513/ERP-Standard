# M34.03 · Engineering change control

[Product-Lifecycle overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Change coordinator** — Request change. Record the source, business context and supporting details.
- **Change board** — Verify completion. Resolve disputed items with a documented decision.
- **Review queue** — Open change impacts and overdue actions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Request change.
2. Identify stock, BOMs and open jobs.
3. Estimate rework.
4. Approve disposition.
5. Verify completion.

**Business rule** — Record a separate disposition for existing stock, unfinished jobs and future orders.

## V2 activity · UC-M34.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Change coordinator"]) --> S0["Request change"]
    S0 --> S1["Identify stock, BOMs and open jobs"]
    S1 --> S2["Estimate rework"]
    S2 --> S3["Approve disposition"]
    S3 --> S4["Verify completion"]
    S4 --> R(["Review outcome M34.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `product_lifecycle.engineering_change`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Change coordinator, Change board | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Change coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Change board | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Product-Lifecycle service | Apply the authorized outcome once |
| `.reverse` | Change board | Request a linked correction where permitted |
| `.export` | Separately authorized Change board | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `engineering_change`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, change_no)`.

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
| `change_no` | text | Required | Change no |
| `design_version_id` | uuid | Required | FK → [design_version](../Product-Lifecycle/Design-revisions.md) |
| `reason` | text | Required | Reason |
| `requested_date` | date | Required | Requested date |

### `change_impact`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, engineering_change_id, line_no)`.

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
| `engineering_change_id` | uuid | Required | FK → `engineering_change` |
| `line_no` | integer | Required | Stable sequence within parent |
| `resource` | text | Required | Resource |
| `source_ref` | text | Required | Scoped source document or external reference |
| `action` | text | Required | Action |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `due` | date | Required | Due |

## Dependencies and acceptance checks

- **References** — [design_version](../Product-Lifecycle/Design-revisions.md), [membership](../Identity/Memberships.md)
- **M34.03-A** — Of ten open jobs, eight continue and two require rework. A release with nine dispositions stays pending.
- **M34.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M34.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
