<!-- LK ERP submodule design -->
# M22.05 · Costing and valuation

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cost accountant** — Select approved costing method and maintain the supporting records in `cost_consumption`.
- **Review** — Controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Stock valuation and cost variance. Filter by permitted organization, status and date. Drill through to `cost_layer` and its source evidence.

## Workflow

1. Select approved costing method.
2. Create receipt layer.
3. Value issues.
4. Allocate later costs.
5. Reconcile ledger.

**Business rule** — Do not overconsume layers. Route late landed costs to remaining inventory and prior consumption under approved policy.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M22.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cost accountant"]) --> S0["Select approved costing method"]
    S0 --> S1["Create receipt layer"]
    S1 --> S2["Value issues"]
    S2 --> S3["Allocate later costs"]
    S3 --> S4["Reconcile ledger"]
    S4 --> R(["Review outcome M22.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.cost_layer`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cost accountant, Controller | Only assigned records and permitted fields |
| `.create`, `.update` | Cost accountant | New or returned drafts only. System events remain append-only |
| `.submit` | Cost accountant | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cost_layer`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, layer_no)`.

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
| `layer_no` | text | Required | Layer no |
| `stock_line_id` | uuid | Required | FK → [stock_line](../Inventory/Stock-ledger.md) |
| `method` | text | Required | Method |
| `opening_qty` | decimal(20,6) | Required | Opening qty |
| `remaining_qty` | decimal(20,6) | Required | Remaining qty |
| `base_cost` | decimal(20,4) | Required | Base cost |

### `cost_consumption`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cost_layer_id, line_no)`.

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
| `cost_layer_id` | uuid | Required | FK → `cost_layer` |
| `line_no` | integer | Required | Stable sequence within parent |
| `issue_id` | uuid | Required | FK → [stock_line](../Inventory/Stock-ledger.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `cost` | decimal(20,4) | Required | Cost |
| `adjustment` | decimal(20,4) | Required | Adjustment |

## Dependencies and acceptance checks

- **References** — [Inventory · Stock ledger](../Inventory/Stock-ledger.md)
- **Used by** — No additional direct record links.
- **M22.05-A** — Run the workflow through “Reconcile ledger”. Confirm the outcome in the stock valuation and cost variance report and inspect the actor, timestamp and source revision.
- **M22.05-B** — Do not overconsume layers. Route late landed costs to remaining inventory and prior consumption under approved policy. Verify the affected records and audit trail after this case.
- **M22.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.cost_layer.approve`. Expect no disclosed record, no business update and a logged denial.
