# M08.09 · Collections and payment promises

[Accounts overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Collections officer** — Identify overdue items. Record the source, business context and supporting details.
- **Credit controller** — Monitor broken promises. Resolve disputed items with a documented decision.
- **Review queue** — Dunning queue and broken payment promises. Show status, owner, affected source and unresolved differences.

## Workflow

1. Identify overdue items.
2. Exclude disputed balances.
3. Issue approved reminders.
4. Agree instalments.
5. Monitor broken promises.

**Business rule** — Recalculate the collectible balance before each reminder. Apportion receipts to existing open items.

## V2 activity · UC-M08.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Collections officer"]) --> S0["Identify overdue items"]
    S0 --> S1["Exclude disputed balances"]
    S1 --> S2["Issue approved reminders"]
    S2 --> S3["Agree instalments"]
    S3 --> S4["Monitor broken promises"]
    S4 --> R(["Review outcome M08.09-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `accounts.collection_plan`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Collections officer, Credit controller | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Collections officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Credit controller | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Accounts service | Apply the authorized outcome once |
| `.reverse` | Credit controller | Request a linked correction where permitted |
| `.export` | Separately authorized Credit controller | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `collection_plan`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, plan_no)`.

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
| `plan_no` | text | Required | Plan no |
| `receivable_id` | uuid | Required | FK → [receivable](../Accounts/Receivables.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `disputed` | decimal(20,4) | Required | Disputed |
| `next_contact` | date | Required | Next contact |

### `promise_instalment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, collection_plan_id, line_no)`.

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
| `collection_plan_id` | uuid | Required | FK → `collection_plan` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `promised` | decimal(20,4) | Required | Promised |
| `collected` | decimal(20,4) | Required | Collected |
| `contact_result` | text | Required | Contact result |
| `reminder_sent_at` | timestamptz | Optional | Last reminder for an overdue instalment |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [receivable](../Accounts/Receivables.md)
- **M08.09-A** — Of 10,000 outstanding, 2,000 disputed and 3,000 just received leave 5,000 eligible for reminder.
- **M08.09-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M08.09-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
