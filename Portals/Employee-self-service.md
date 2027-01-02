# M37.04 · Employee self-service

[Portals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Employee** — Verify own employment. Record the source, business context and supporting details.
- **HR reviewer** — Notify employee. Resolve disputed items with a documented decision.
- **Review queue** — Employee request turnaround and pending verification. Show status, owner, affected source and unresolved differences.

## Workflow

1. Verify own employment.
2. View released documents.
3. Request correction or leave.
4. Route to owner.
5. Notify employee.

**Business rule** — Route bank changes to independent verification. Keep salary, grievance and medical details out of manager queues.

## V2 activity · UC-M37.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Employee"]) --> S0["Verify own employment"]
    S0 --> S1["View released documents"]
    S1 --> S2["Request correction or leave"]
    S2 --> S3["Route to owner"]
    S3 --> S4["Notify employee"]
    S4 --> R(["Review outcome M37.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `portals.staff_request`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Employee, HR reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Employee | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | HR reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Portals service | Apply the authorized outcome once |
| `.reverse` | HR reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized HR reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Only the subject employee can start a self-service request. HR routes salary and medical cases through restricted queues.

## Database tables and fields

Proposed logical record definitions for future design review.

### `staff_request`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, request_no)`.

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
| `request_no` | text | Required | Request no |
| `portal_mandate_id` | uuid | Required | FK → [portal_mandate](../Portals/Delegated-access.md) |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `category` | text | Required | Category |
| `submitted_at` | timestamptz | Required | Submitted at |

### `staff_request_step`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, staff_request_id, line_no)`.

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
| `staff_request_id` | uuid | Required | FK → `staff_request` |
| `line_no` | integer | Required | Stable sequence within parent |
| `assigned_to_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decision` | text | Required | Decision |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `decided_at` | timestamptz | Optional | Decided at |

## Dependencies and acceptance checks

- **References** — [document](../Documents/Attachments-and-versions.md), [employment](../HR/Contracts-and-appointments.md), [membership](../Identity/Memberships.md), [portal_mandate](../Portals/Delegated-access.md)
- **M37.04-A** — A payslip remains inaccessible to a colleague even through a forwarded download link.
- **M37.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M37.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
