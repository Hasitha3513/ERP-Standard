<!-- LK ERP submodule design -->
# M28.01 · Estimates and BOQ

[Projects overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Quantity surveyor** — Estimate quantities and maintain the supporting records in `boq_item`.
- **Review** — Project manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — BOQ value and estimated margin. Filter by permitted organization, status and date. Drill through to `project` and its source evidence.

## Workflow

1. Estimate quantities.
2. Calculate costs and price.
3. Review margin.
4. Approve baseline.

**Business rule** — Freeze signed quantities and rates. Subsequent increases require a variation rather than overwriting baseline.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M28.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Quantity surveyor"]) --> S0["Estimate quantities"]
    S0 --> S1["Calculate costs and price"]
    S1 --> S2["Review margin"]
    S2 --> S3["Approve baseline"]
    S3 --> R(["Review outcome M28.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `projects.project`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Quantity surveyor, Project manager | Only assigned records and permitted fields |
| `.create`, `.update` | Quantity surveyor | New or returned drafts only. System events remain append-only |
| `.submit` | Quantity surveyor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Project manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Projects service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Project manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Project manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `project`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_no)`.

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
| `project_no` | text | Required | Project no |
| `name` | text | Required | Name |
| `customer_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `manager_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `starts` | date | Required | Starts |
| `ends` | date | Required | Ends |
| `currency` | text | Required | Currency |

### `boq_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, project_id, line_no)`.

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
| `project_id` | uuid | Required | FK → `project` |
| `line_no` | integer | Required | Stable sequence within parent |
| `item_code` | text | Required | Item code |
| `description` | text | Required | Description |
| `unit_id` | uuid | Required | FK → [unit](../Master-Data/Units-and-conversions.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `cost_rate` | decimal(20,4) | Required | Cost rate |
| `sell_rate` | decimal(20,4) | Required | Sell rate |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md)
- **Used by** — [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md), [Master-Data · Cost centres](../Master-Data/Cost-centres.md), [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md), [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md), [Projects · Variations](../Projects/Variations.md)
- **M28.01-A** — Run the workflow through “Approve baseline”. Confirm the outcome in the boq value and estimated margin report and inspect the actor, timestamp and source revision.
- **M28.01-B** — Freeze signed quantities and rates. Subsequent increases require a variation rather than overwriting baseline. Verify the affected records and audit trail after this case.
- **M28.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `projects.project.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) · [Strategy · Benefits review](../Strategy/Benefits-review.md) · [Strategy · Portfolio selection](../Strategy/Portfolio-selection.md)

## Handoff control

A selected initiative can become a project only after its funding authority is confirmed. Maintain a trace from investment option through project baseline to the independent benefits review.

See [M39.03 · Portfolio selection](../Strategy/Portfolio-selection.md).
