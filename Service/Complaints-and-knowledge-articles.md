# M29.05 · Complaints and knowledge articles

[Service overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Service agent** — Acknowledge complaint. Record the source, business context and supporting details.
- **Service manager** — Publish sanitized learning. Resolve disputed items with a documented decision.
- **Review queue** — Repeat complaints and verified resolutions. Show status, owner, affected source and unresolved differences.

## Workflow

1. Acknowledge complaint.
2. Investigate linked incidents.
3. Agree remedy.
4. Verify satisfaction.
5. Publish sanitized learning.

**Business rule** — Publishing a reusable article requires separate review and removal of customer details.

## V2 activity · UC-M29.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Service agent"]) --> S0["Acknowledge complaint"]
    S0 --> S1["Investigate linked incidents"]
    S1 --> S2["Agree remedy"]
    S2 --> S3["Verify satisfaction"]
    S3 --> S4["Publish sanitized learning"]
    S4 --> R(["Review outcome M29.05-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `service.complaint`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Service agent, Service manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Service agent | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Service manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Service service | Apply the authorized outcome once |
| `.reverse` | Service manager | Request a linked correction where permitted |
| `.export` | Separately authorized Service manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `complaint.desired_outcome`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `complaint`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, complaint_no)`.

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
| `complaint_no` | text | Required | Complaint no |
| `ticket_id` | uuid | Required | FK → [ticket](../Service/Tickets-and-SLAs.md) |
| `category` | text | Required | Category |
| `received_at` | timestamptz | Required | Received at |
| `desired_outcome` | text | Required | Desired outcome · Restricted |

### `resolution_note`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, complaint_id, line_no)`.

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
| `complaint_id` | uuid | Required | FK → `complaint` |
| `line_no` | integer | Required | Stable sequence within parent |
| `root_cause` | text | Required | Root cause |
| `action` | text | Required | Action |
| `public_summary` | text | Optional | Public summary |
| `verified_at` | timestamptz | Optional | Verified at |
| `publication_decision` | text | Optional | Approved, rejected or held after privacy review |
| `article_revision` | integer | Optional | Published knowledge article revision |

## Dependencies and acceptance checks

- **References** — [ticket](../Service/Tickets-and-SLAs.md)
- **M29.05-A** — Two complaints share one fault. Retain two customer responses and one approved reusable resolution.
- **M29.05-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M29.05-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
