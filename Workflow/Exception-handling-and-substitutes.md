# M04.05 · Exception handling and substitutes

[Workflow overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Process coordinator** — Detect missing route. Record the source, business context and supporting details.
- **Independent process owner** — Resume original revision. Resolve disputed items with a documented decision.
- **Review queue** — Blocked requests and substitute decisions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Detect missing route.
2. Hold request.
3. Identify eligible substitute.
4. Record decision.
5. Resume original revision.

**Business rule** — Never interpret timeout as consent. Apply existing separation of duties to emergency substitutes.

## V2 activity · UC-M04.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Process coordinator"]) --> S0["Detect missing route"]
    S0 --> S1["Hold request"]
    S1 --> S2["Identify eligible substitute"]
    S2 --> S3["Record decision"]
    S3 --> S4["Resume original revision"]
    S4 --> R(["Review outcome M04.05-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `workflow.process_exception`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Process coordinator, Independent process owner | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Process coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Independent process owner | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Workflow service | Apply the authorized outcome once |
| `.reverse` | Independent process owner | Request a linked correction where permitted |
| `.export` | Separately authorized Independent process owner | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `process_exception`

Primary key `(tenant_id, id)`. Unique `(tenant_id, exception_no)`.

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
| `exception_no` | text | Required | Exception no |
| `approval_case_id` | uuid | Required | FK → [approval_case](../Workflow/Approval-inbox.md) |
| `category` | text | Required | Category |
| `due_at` | timestamptz | Required | Due at |
| `reason` | text | Required | Reason |

### `exception_step`

Primary key `(tenant_id, id)`. Unique `(tenant_id, process_exception_id, line_no)`.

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
| `process_exception_id` | uuid | Required | FK → `process_exception` |
| `line_no` | integer | Required | Stable sequence within parent |
| `actor_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decision` | text | Required | Decision |
| `decided_at` | timestamptz | Required | Decided at |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [approval_case](../Workflow/Approval-inbox.md), [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md)
- **M04.05-A** — An absent reviewer delegates to the requester. Keep the request held and route to another authorized reviewer.
- **M04.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M04.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
