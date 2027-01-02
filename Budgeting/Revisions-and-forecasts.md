<!-- LK ERP submodule design -->
# M11.03 · Revisions and forecasts

[Budgeting overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Budget planner** — Request adjustment and maintain the supporting records in `budget_delta`.
- **Review** — Finance director handles exceptions and controlled decisions within the assigned scope.
- **Report** — Forecast variance and revision trail. Filter by permitted organization, status and date. Drill through to `budget_change` and its source evidence.

## Workflow

1. Request adjustment.
2. Compare forecast to actual.
3. Approve revision.
4. Publish new ceiling.

**Business rule** — Transfers must net to zero unless additional funding is approved. Forecast scenarios never change spending authority.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M11.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Budget planner"]) --> S0["Request adjustment"]
    S0 --> S1["Compare forecast to actual"]
    S1 --> S2["Approve revision"]
    S2 --> S3["Publish new ceiling"]
    S3 --> R(["Review outcome M11.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `budgeting.budget_change`.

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


### `budget_change`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, change_no)`.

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
| `change_no` | text | Required | Change no |
| `budget_id` | uuid | Required | FK → [budget](../Budgeting/Budget-scenarios.md) |
| `reason` | text | Required | Reason |
| `effective_date` | date | Required | Effective date |
| `change_type` | text | Required | Change type |

### `budget_delta`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, budget_change_id, line_no)`.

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
| `budget_change_id` | uuid | Required | FK → `budget_change` |
| `line_no` | integer | Required | Stable sequence within parent |
| `budget_line_id` | uuid | Required | FK → [budget_line](../Budgeting/Budget-scenarios.md) |
| `change` | decimal(20,4) | Required | Change |
| `projected_actual` | decimal(20,4) | Required | Projected actual |

## Dependencies and acceptance checks

- **References** — [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md)
- **Used by** — No additional direct record links.
- **M11.03-A** — Run the workflow through “Publish new ceiling”. Confirm the outcome in the forecast variance and revision trail report and inspect the actor, timestamp and source revision.
- **M11.03-B** — Transfers must net to zero unless additional funding is approved. Forecast scenarios never change spending authority. Verify the affected records and audit trail after this case.
- **M11.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `budgeting.budget_change.approve`. Expect no disclosed record, no business update and a logged denial.
