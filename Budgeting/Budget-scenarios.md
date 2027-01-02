<!-- LK ERP submodule design -->
# M11.01 · Budget scenarios

[Budgeting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Budget planner** — Collect department proposals and maintain the supporting records in `budget_line`, `budget_approval`.
- **Review** — Finance director handles exceptions and controlled decisions within the assigned scope.
- **Report** — Budget by period and department. Filter by permitted organization, status and date. Drill through to `budget` and its source evidence.

## Workflow

1. Collect department proposals.
2. Compare operating and capital scenarios.
3. Allocate periods.
4. Approve baseline.

**Business rule** — Reject duplicate centre-account-period combinations within a revision. Freeze approved baseline.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M11.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Budget planner"]) --> S0["Collect department proposals"]
    S0 --> S1["Compare operating and capital scenarios"]
    S1 --> S2["Allocate periods"]
    S2 --> S3["Approve baseline"]
    S3 --> R(["Review outcome M11.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `budgeting.budget`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Budget planner, Finance director | Only assigned records and permitted fields |
| `.create`, `.update` | Budget planner | New or returned drafts only. System events remain append-only |
| `.submit` | Budget planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance director | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Budgeting service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance director | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance director | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `budget`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, budget_no, revision)`.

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
| `budget_no` | text | Required | Budget no |
| `fiscal_year` | integer | Required | Fiscal year |
| `scenario` | text | Required | Scenario |
| `budget_type` | text | Required | Budget type |
| `currency` | text | Required | Currency |
| `revision` | integer | Required | Revision |

### `budget_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, budget_id, line_no)`.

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
| `budget_id` | uuid | Required | FK → `budget` |
| `line_no` | integer | Required | Stable sequence within parent |
| `cost_centre_id` | uuid | Required | FK → [cost_centre](../Master-Data/Cost-centres.md) |
| `gl_account_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |
| `fiscal_period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `ceiling` | decimal(20,4) | Required | Ceiling |

### `budget_approval`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, budget_id, line_no)`.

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
| `budget_id` | uuid | Required | FK → `budget` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `decided_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `decided_at` | timestamptz | Required | Decided at |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

## Dependencies and acceptance checks

- **References** — [Master-Data · Cost centres](../Master-Data/Cost-centres.md), [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — [Budgeting · Revisions and forecasts](../Budgeting/Revisions-and-forecasts.md), [Budgeting · Reservations and commitments](../Budgeting/Reservations-and-commitments.md), [HR · Workforce planning](../HR/Workforce-planning.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md)
- **M11.01-A** — Run the workflow through “Approve baseline”. Confirm the outcome in the budget by period and department report and inspect the actor, timestamp and source revision.
- **M11.01-B** — Reject duplicate centre-account-period combinations within a revision. Freeze approved baseline. Verify the affected records and audit trail after this case.
- **M11.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `budgeting.budget.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Budgeting · Rolling forecasts and scenarios](../Budgeting/Rolling-forecasts-and-scenarios.md)
