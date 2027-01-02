# M02.07 · Access recertification

[Identity overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Access analyst** — Snapshot active grants. Record the source, business context and supporting details.
- **Independent access reviewer** — Revoke and verify. Resolve disputed items with a documented decision.
- **Review queue** — Overdue reviews and verified revocations. Show status, owner, affected source and unresolved differences.

## Workflow

1. Snapshot active grants.
2. Detect orphaned and incompatible rights.
3. Collect owner decisions.
4. Revoke and verify.

**Business rule** — Each reviewed item must identify exactly one role assignment or service grant. Review combined access including temporary cover and service identities. Unanswered reviews require escalation.

## V2 activity · UC-M02.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Access analyst"]) --> S0["Snapshot active grants"]
    S0 --> S1["Detect orphaned and incompatible rights"]
    S1 --> S2["Collect owner decisions"]
    S2 --> S3["Revoke and verify"]
    S3 --> R(["Review outcome M02.07-A"])
```

## Permissions

Scope — Selected tenant, narrowed to the organizational scope of the source record. Permission prefix — `identity.access_campaign`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Access analyst, Independent access reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Access analyst | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Independent access reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Identity service | Apply the authorized outcome once |
| `.reverse` | Independent access reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Independent access reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `access_campaign`

Primary key `(tenant_id, id)`. Unique `(tenant_id, campaign_no)`.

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
| `campaign_no` | text | Required | Campaign no |
| `cutoff` | date | Required | Cutoff |
| `due` | date | Required | Due |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `grant_review`

Primary key `(tenant_id, id)`. Unique `(tenant_id, access_campaign_id, line_no)`.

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
| `access_campaign_id` | uuid | Required | FK → `access_campaign` |
| `line_no` | integer | Required | Stable sequence within parent |
| `role_assignment_id` | uuid | Optional | FK → [role_assignment](../Identity/Role-assignments.md) |
| `decision` | text | Required | Decision |
| `justification` | text | Required | Justification |
| `reviewer_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `service_grant_id` | uuid | Optional | FK → [service_grant](../Identity/Service-accounts.md) |

## Dependencies and acceptance checks

- **References** — [membership](../Identity/Memberships.md), [role_assignment](../Identity/Role-assignments.md)
- **M02.07-A** — A transferred employee loses the old approval scope while retaining the new department assignment.
- **M02.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M02.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
