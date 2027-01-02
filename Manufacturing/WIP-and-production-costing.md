<!-- LK ERP submodule design -->
# M26.07 · WIP and production costing

[Manufacturing overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cost accountant** — Collect materials and labour and maintain the supporting records in `cost_element`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unit costs and production variance. Filter by permitted organization, status and date. Drill through to `job_cost` and its source evidence.

## Workflow

1. Collect materials and labour.
2. Apply overhead.
3. Value output.
4. Reconcile WIP.
5. Post variances.

**Business rule** — Opening WIP plus inputs less transfers and recognized losses equals closing WIP. Block duplicate cost source references.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M26.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cost accountant"]) --> S0["Collect materials and labour"]
    S0 --> S1["Apply overhead"]
    S1 --> S2["Value output"]
    S2 --> S3["Reconcile WIP"]
    S3 --> S4["Post variances"]
    S4 --> R(["Review outcome M26.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `manufacturing.job_cost`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cost accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Cost accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Cost accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Manufacturing service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `job_cost`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, costing_no)`.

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
| `costing_no` | text | Required | Costing no |
| `production_order_id` | uuid | Required | FK → [production_order](../Manufacturing/Work-orders-and-consumption.md) |
| `fiscal_period_id` | uuid | Required | FK → [fiscal_period](../Accounts/Period-close-and-statements.md) |
| `opening_wip` | decimal(20,4) | Required | Opening wip |
| `closing_wip` | decimal(20,4) | Required | Closing wip |

### `cost_element`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, job_cost_id, line_no)`.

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
| `job_cost_id` | uuid | Required | FK → `job_cost` |
| `line_no` | integer | Required | Stable sequence within parent |
| `category` | text | Required | Category |
| `source_ref` | text | Required | Source ref |
| `actual` | decimal(20,4) | Required | Actual |
| `standard` | decimal(20,4) | Required | Standard |
| `variance` | decimal(20,4) | Required | Variance |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md)
- **Used by** — No additional direct record links.
- **M26.07-A** — Run the workflow through “Post variances”. Confirm the outcome in the unit costs and production variance report and inspect the actor, timestamp and source revision.
- **M26.07-B** — Opening WIP plus inputs less transfers and recognized losses equals closing WIP. Block duplicate cost source references. Verify the affected records and audit trail after this case.
- **M26.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `manufacturing.job_cost.approve`. Expect no disclosed record, no business update and a logged denial.
