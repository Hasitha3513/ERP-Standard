<!-- LK ERP submodule design -->
# M22.07 · Replenishment

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Inventory planner** — Project available stock and maintain the supporting records in `supply_proposal`.
- **Review** — Inventory manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Shortage dates and replenishment proposals. Filter by permitted organization, status and date. Drill through to `reorder_rule` and its source evidence.

## Workflow

1. Project available stock.
2. Compare minimum.
3. Round to order multiples.
4. Release supply request.

**Business rule** — Subtract confirmed inbound supply only once and suppress duplicate open suggestions.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M22.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Inventory planner"]) --> S0["Project available stock"]
    S0 --> S1["Compare minimum"]
    S1 --> S2["Round to order multiples"]
    S2 --> S3["Release supply request"]
    S3 --> R(["Review outcome M22.07-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.reorder_rule`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Inventory planner, Inventory manager | Only assigned records and permitted fields |
| `.create`, `.update` | Inventory planner | New or returned drafts only. System events remain append-only |
| `.submit` | Inventory planner | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Inventory manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Inventory manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Inventory manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `reorder_rule`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, rule_no)`.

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
| `rule_no` | text | Required | Rule no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `minimum` | decimal(20,6) | Required | Minimum |
| `target` | decimal(20,6) | Required | Target |
| `lead_days` | integer | Required | Lead days |

### `supply_proposal`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, reorder_rule_id, line_no)`.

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
| `reorder_rule_id` | uuid | Required | FK → `reorder_rule` |
| `line_no` | integer | Required | Stable sequence within parent |
| `needed_on` | date | Required | Needed on |
| `available` | decimal(20,6) | Required | Available |
| `inbound` | decimal(20,6) | Required | Inbound |
| `demand` | decimal(20,6) | Required | Demand |
| `suggested` | decimal(20,6) | Required | Suggested |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — No additional direct record links.
- **M22.07-A** — Run the workflow through “Release supply request”. Confirm the outcome in the shortage dates and replenishment proposals report and inspect the actor, timestamp and source revision.
- **M22.07-B** — Subtract confirmed inbound supply only once and suppress duplicate open suggestions. Verify the affected records and audit trail after this case.
- **M22.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.reorder_rule.approve`. Expect no disclosed record, no business update and a logged denial.
