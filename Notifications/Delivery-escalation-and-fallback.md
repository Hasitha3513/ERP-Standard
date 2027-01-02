# M06.04 · Delivery escalation and fallback

[Notifications overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Communications officer** — Classify notice. Record the source, business context and supporting details.
- **Privacy reviewer** — Reconcile outcomes. Resolve disputed items with a documented decision.
- **Review queue** — Overdue critical notices and suppressed attempts. Show status, owner, affected source and unresolved differences.

## Workflow

1. Classify notice.
2. Resolve permitted channels.
3. Wait for evidence.
4. Escalate undelivered notices.
5. Reconcile outcomes.

**Business rule** — Fallback cannot bypass consent or send sensitive content to an unverified address.

## V2 activity · UC-M06.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Communications officer"]) --> S0["Classify notice"]
    S0 --> S1["Resolve permitted channels"]
    S1 --> S2["Wait for evidence"]
    S2 --> S3["Escalate undelivered notices"]
    S3 --> S4["Reconcile outcomes"]
    S4 --> R(["Review outcome M06.04-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `notifications.notice_policy`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Communications officer, Privacy reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Communications officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Privacy reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Notifications service | Apply the authorized outcome once |
| `.reverse` | Privacy reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Privacy reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `notice_policy`

Primary key `(tenant_id, id)`. Unique `(tenant_id, policy_no)`.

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
| `policy_no` | text | Required | Policy no |
| `purpose` | text | Required | Purpose |
| `urgency` | text | Required | Urgency |
| `max_delay_minutes` | integer | Required | Max delay minutes |

### `fallback_route`

Primary key `(tenant_id, id)`. Unique `(tenant_id, notice_policy_id, line_no)`.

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
| `notice_policy_id` | uuid | Required | FK → `notice_policy` |
| `line_no` | integer | Required | Stable sequence within parent |
| `priority` | integer | Required | Priority |
| `channel` | text | Required | Channel |
| `recipient_role` | text | Required | Recipient role |
| `allowed_hours` | text | Required | Allowed hours |

## Dependencies and acceptance checks

- **References** — [Shared record conventions](../Design/Data-Contract.md)
- **M06.04-A** — A payroll email fails. A permitted alternative may notify the employee to sign in without exposing salary.
- **M06.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M06.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
