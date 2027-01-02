<!-- LK ERP submodule design -->
# M03.02 · Cost centres

[Master-Data overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Finance planner** — Define hierarchy and maintain the supporting records in `centre_allocation`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Cost allocation tree. Filter by permitted organization, status and date. Drill through to `cost_centre` and its source evidence.

## Workflow

1. Define hierarchy.
2. Assign owner.
3. Split costs.
4. Publish effective allocation.

**Business rule** — Reject cycles and simultaneous allocations totalling anything other than 100 percent.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M03.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Finance planner"]) --> S0["Define hierarchy"]
    S0 --> S1["Assign owner"]
    S1 --> S2["Split costs"]
    S2 --> S3["Publish effective allocation"]
    S3 --> R(["Review outcome M03.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `master_data.cost_centre`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Finance planner, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Finance planner | New or returned drafts only. System events remain append-only |
| `.submit` | Finance planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Master-Data service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cost_centre`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, centre_code)`.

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
| `centre_code` | text | Required | Centre code |
| `label` | text | Required | Label |
| `parent_id` | uuid | Optional | FK → `cost_centre` |
| `manager_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

### `centre_allocation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cost_centre_id, line_no)`.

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
| `cost_centre_id` | uuid | Required | FK → `cost_centre` |
| `line_no` | integer | Required | Stable sequence within parent |
| `project_id` | uuid | Optional | FK → [project](../Projects/Estimates-and-BOQ.md) |
| `weight` | decimal(20,10) | Required | Weight |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md)
- **Used by** — [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [HR · Workforce planning](../HR/Workforce-planning.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md)
- **M03.02-A** — Run the workflow through “Publish effective allocation”. Confirm the outcome in the cost allocation tree report and inspect the actor, timestamp and source revision.
- **M03.02-B** — Reject cycles and simultaneous allocations totalling anything other than 100 percent. Verify the affected records and audit trail after this case.
- **M03.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `master_data.cost_centre.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md)
