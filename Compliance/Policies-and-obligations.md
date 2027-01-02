<!-- LK ERP submodule design -->
# M31.02 · Policies and obligations

[Compliance overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Compliance officer** — Register obligation and maintain the supporting records in `obligation_task`.
- **Review** — Compliance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Policy acknowledgements and overdue obligations. Filter by permitted organization, status and date. Drill through to `obligation` and its source evidence.

## Workflow

1. Register obligation.
2. Assign owner.
3. Schedule evidence.
4. Verify completion.
5. Renew.

**Business rule** — Do not infer compliance from uploaded files alone. Require a decision for overdue or incomplete evidence.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M31.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Compliance officer"]) --> S0["Register obligation"]
    S0 --> S1["Assign owner"]
    S1 --> S2["Schedule evidence"]
    S2 --> S3["Verify completion"]
    S3 --> S4["Renew"]
    S4 --> R(["Review outcome M31.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `compliance.obligation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Compliance officer, Compliance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Compliance officer | New or returned drafts only. System events remain append-only |
| `.submit` | Compliance officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Compliance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Compliance service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Compliance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Compliance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `obligation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, obligation_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `obligation_no` | text | Required | Obligation no |
| `authority` | text | Required | Authority |
| `category` | text | Required | Category |
| `policy_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `owner_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `obligation_task`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, obligation_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable record identifier |
| `state` | text | Required | Lifecycle status |
| `version` | integer | Required | Optimistic lock, starts at 1 |
| `created_at` | timestamptz | Required | Creation time in UTC |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Last change in UTC |
| `updated_by` | uuid | Required | Last principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `obligation_id` | uuid | Required | FK → `obligation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `due` | date | Required | Due |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `completed_at` | timestamptz | Optional | Completed at |
| `reviewer_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M31.02-A** — Run the workflow through “Renew”. Confirm the outcome in the policy acknowledgements and overdue obligations report and inspect the actor, timestamp and source revision.
- **M31.02-B** — Do not infer compliance from uploaded files alone. Require a decision for overdue or incomplete evidence. Verify the affected records and audit trail after this case.
- **M31.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `compliance.obligation.approve`. Expect no disclosed record, no business update and a logged denial.
