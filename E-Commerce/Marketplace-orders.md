<!-- LK ERP submodule design -->
# M20.04 · Marketplace orders

[E-Commerce overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Channel operator** — Import order and maintain the supporting records in `channel_item`.
- **Review** — Fulfilment lead handles exceptions and controlled decisions within the assigned scope.
- **Report** — Marketplace dispatch compliance. Filter by permitted organization, status and date. Drill through to `channel_order` and its source evidence.

## Workflow

1. Import order.
2. Map products.
3. Create sales order.
4. Send shipment update.
5. Resolve cancellation.

**Business rule** — Scope external keys by channel. A shipped line needs a return instead of a cancellation.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M20.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Channel operator"]) --> S0["Import order"]
    S0 --> S1["Map products"]
    S1 --> S2["Create sales order"]
    S2 --> S3["Send shipment update"]
    S3 --> S4["Resolve cancellation"]
    S4 --> R(["Review outcome M20.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `e_commerce.channel_order`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Channel operator, Fulfilment lead | Only assigned records and permitted fields |
| `.create`, `.update` | Channel operator | New or returned drafts only. System events remain append-only |
| `.submit` | Channel operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Fulfilment lead | Independent review where required. Record reasons for returns |
| `.execute` | Scoped E-Commerce service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Fulfilment lead | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Fulfilment lead | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `channel_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, channel_id, external_order_key)`.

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
| `external_order_key` | text | Required | External order key |
| `channel_id` | uuid | Required | FK → [channel](../E-Commerce/Online-catalogue.md) |
| `sales_order_id` | uuid | Optional | FK → [sales_order](../Sales/Orders-and-backorders.md) |
| `ordered_at` | timestamptz | Required | Ordered at |
| `ship_by` | timestamptz | Required | Ship by |

### `channel_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, channel_order_id, line_no)`.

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
| `channel_order_id` | uuid | Required | FK → `channel_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `external_line` | text | Required | External line |
| `listing_id` | uuid | Required | FK → [listing](../E-Commerce/Online-catalogue.md) |
| `ordered` | decimal(20,6) | Required | Ordered |
| `fulfilled` | decimal(20,6) | Required | Fulfilled |
| `cancelled` | decimal(20,6) | Required | Cancelled |

## Dependencies and acceptance checks

- **References** — [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md)
- **Used by** — [E-Commerce · Settlement fees](../E-Commerce/Settlement-fees.md)
- **M20.04-A** — Run the workflow through “Resolve cancellation”. Confirm the outcome in the marketplace dispatch compliance report and inspect the actor, timestamp and source revision.
- **M20.04-B** — Scope external keys by channel. A shipped line needs a return instead of a cancellation. Verify the affected records and audit trail after this case.
- **M20.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `e_commerce.channel_order.approve`. Expect no disclosed record, no business update and a logged denial.
