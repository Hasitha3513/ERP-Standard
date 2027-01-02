<!-- LK ERP submodule design -->
# M18.04 · Orders and backorders

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Order clerk** — Confirm terms and maintain the supporting records in `sales_line`, `order_address`.
- **Review** — Sales manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Open demand and fill rate. Filter by permitted organization, status and date. Drill through to `sales_order` and its source evidence.

## Workflow

1. Confirm terms.
2. Check credit.
3. Reserve available stock.
4. Split shortage.
5. Release fulfilment.

**Business rule** — Ordered less cancelled and accepted quantities is open demand. Never count a backorder twice on replenishment.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M18.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Order clerk"]) --> S0["Confirm terms"]
    S0 --> S1["Check credit"]
    S1 --> S2["Reserve available stock"]
    S2 --> S3["Split shortage"]
    S3 --> S4["Release fulfilment"]
    S4 --> R(["Review outcome M18.04-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.sales_order`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Order clerk, Sales manager | Only assigned records and permitted fields |
| `.create`, `.update` | Order clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Order clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Sales manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Sales manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Sales manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Require explicit field access for `order_address.address_snapshot`.

## Database tables and fields


### `sales_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, order_no)`.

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
| `order_no` | text | Required | Order no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `quotation_id` | uuid | Optional | FK → [quotation](../Sales/Quotations-and-discounts.md) |
| `sales_agreement_id` | uuid | Optional | FK → [sales_agreement](../Sales/Sales-agreements.md) |
| `requested_on` | date | Required | Requested on |
| `currency` | text | Required | Currency |

### `sales_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_order_id, line_no)`.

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
| `sales_order_id` | uuid | Required | FK → `sales_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `ordered` | decimal(20,6) | Required | Ordered |
| `reserved` | decimal(20,6) | Required | Reserved |
| `delivered` | decimal(20,6) | Required | Delivered |
| `unit_price` | decimal(20,4) | Required | Unit price |
| `cancelled` | decimal(20,6) | Required | Cancelled |

### `order_address`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_order_id, line_no)`.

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
| `sales_order_id` | uuid | Required | FK → `sales_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `purpose` | text | Required | Purpose |
| `address_snapshot` | text | Required | Address snapshot · Restricted |
| `district` | text | Required | District |
| `postal_code` | text | Optional | Postal code |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md), [Sales · Sales agreements](../Sales/Sales-agreements.md)
- **Used by** — [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md), [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md)
- **M18.04-A** — Run the workflow through “Release fulfilment”. Confirm the outcome in the open demand and fill rate report and inspect the actor, timestamp and source revision.
- **M18.04-B** — Ordered less cancelled and accepted quantities is open demand. Never count a backorder twice on replenishment. Verify the affected records and audit trail after this case.
- **M18.04-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.sales_order.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Planning · Available to promise](../Planning/Available-to-promise.md) · [Portals · Customer self-service](../Portals/Customer-self-service.md) · [Sales · Direct shipment](../Sales/Direct-shipment.md)

## Handoff control

A promised future receipt is not available physical stock. Show the promised date, supporting supply, confirmation status and affected customers when supply slips.

See [M35.04 · Available to promise](../Planning/Available-to-promise.md).
