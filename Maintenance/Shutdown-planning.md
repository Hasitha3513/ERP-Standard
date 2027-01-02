# M25.05 · Shutdown planning

[Maintenance overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Maintenance planner** — Group jobs into downtime window. Record the source, business context and supporting details.
- **Operations manager** — Obtain verified handback. Resolve disputed items with a documented decision.
- **Review queue** — Shutdown readiness and delayed handback. Show status, owner, affected source and unresolved differences.

## Workflow

1. Group jobs into downtime window.
2. Check parts and dependencies.
3. Coordinate outage.
4. Obtain verified handback.

**Business rule** — Completing one work order cannot lift a shared equipment restriction.

## V2 activity · UC-M25.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Maintenance planner"]) --> S0["Group jobs into downtime window"]
    S0 --> S1["Check parts and dependencies"]
    S1 --> S2["Coordinate outage"]
    S2 --> S3["Obtain verified handback"]
    S3 --> R(["Review outcome M25.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `maintenance.shutdown`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Maintenance planner, Operations manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Maintenance planner | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Operations manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Maintenance service | Apply the authorized outcome once |
| `.reverse` | Operations manager | Request a linked correction where permitted |
| `.export` | Separately authorized Operations manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `shutdown`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shutdown_no)`.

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
| `shutdown_no` | text | Required | Shutdown no |
| `starts_at` | timestamptz | Required | Starts at |
| `ends_at` | timestamptz | Required | Ends at |
| `coordinator_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `shutdown_job`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, shutdown_id, line_no)`.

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
| `shutdown_id` | uuid | Required | FK → `shutdown` |
| `line_no` | integer | Required | Stable sequence within parent |
| `repair_order_id` | uuid | Required | FK → [repair_order](../Maintenance/Work-orders-and-spares.md) |
| `sequence_no` | integer | Required | Sequence no |
| `dependency_ref` | text | Optional | Dependency ref |
| `release_evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [membership](../Identity/Memberships.md), [repair_order](../Maintenance/Work-orders-and-spares.md)
- **M25.05-A** — Three repairs share a shutdown. Two pass verification and one remains blocked. Keep affected equipment unavailable.
- **M25.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M25.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
