<!-- LK ERP submodule design -->
# M14.01 · Workforce planning

[HR overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **HR planner** — Forecast staffing and maintain the supporting records in `vacancy`, `position_budget`.
- **Review** — Department head handles exceptions and controlled decisions within the assigned scope.
- **Report** — Open positions and headcount gap. Filter by permitted organization, status and date. Drill through to `position` and its source evidence.

## Workflow

1. Forecast staffing.
2. Compare filled positions.
3. Request funded vacancies.
4. Release openings.

**Business rule** — Block cyclic reporting and hiring above funded capacity without an approved revision.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M14.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["HR planner"]) --> S0["Forecast staffing"]
    S0 --> S1["Compare filled positions"]
    S1 --> S2["Request funded vacancies"]
    S2 --> S3["Release openings"]
    S3 --> R(["Review outcome M14.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `hr.position`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | HR planner, Department head | Only assigned records and permitted fields |
| `.create`, `.update` | HR planner | New or returned drafts only. System events remain append-only |
| `.submit` | HR planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Department head | Independent review where required. Record reasons for returns |
| `.execute` | Scoped HR service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Department head | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Department head | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `position`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, position_code)`.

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
| `position_code` | text | Required | Position code |
| `title` | text | Required | Title |
| `cost_centre_id` | uuid | Required | FK → [cost_centre](../Master-Data/Cost-centres.md) |
| `grade` | text | Required | Grade |
| `reports_to_id` | uuid | Optional | FK → `position` |
| `approved_fte` | decimal(20,6) | Required | Approved fte |

### `vacancy`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, position_id, line_no)`.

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
| `position_id` | uuid | Required | FK → `position` |
| `line_no` | integer | Required | Stable sequence within parent |
| `opening_no` | text | Required | Opening no |
| `needed_by` | date | Required | Needed by |
| `justification` | text | Required | Justification |
| `budget_line_id` | uuid | Optional | FK → [budget_line](../Budgeting/Budget-scenarios.md) |
| `slots` | integer | Required | Slots |

### `position_budget`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, position_id, line_no)`.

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
| `position_id` | uuid | Required | FK → `position` |
| `line_no` | integer | Required | Stable sequence within parent |
| `fiscal_year` | integer | Required | Fiscal year |
| `approved_amount` | decimal(20,4) | Required | Approved amount |
| `currency` | text | Required | Currency |

## Dependencies and acceptance checks

- **References** — [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md), [Master-Data · Cost centres](../Master-Data/Cost-centres.md)
- **Used by** — [HR · Recruitment](../HR/Recruitment.md), [HR · Contracts and appointments](../HR/Contracts-and-appointments.md), [HR · Employment offers](../HR/Employment-offers.md), [HR · Transfers and promotions](../HR/Transfers-and-promotions.md), [HR · Succession](../HR/Succession.md)
- **M14.01-A** — Run the workflow through “Release openings”. Confirm the outcome in the open positions and headcount gap report and inspect the actor, timestamp and source revision.
- **M14.01-B** — Block cyclic reporting and hiring above funded capacity without an approved revision. Verify the affected records and audit trail after this case.
- **M14.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `hr.position.approve`. Expect no disclosed record, no business update and a logged denial.
