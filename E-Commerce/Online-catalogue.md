<!-- LK ERP submodule design -->
# M20.01 · Online catalogue

[E-Commerce overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Catalogue editor** — Map SKUs and maintain the supporting records in `listing`.
- **Review** — Channel manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Listing errors and stale feeds. Filter by permitted organization, status and date. Drill through to `channel` and its source evidence.

## Workflow

1. Map SKUs.
2. Publish price and availability.
3. Refresh stock feeds.
4. Withdraw listing.

**Business rule** — Never publish negative quantity. Deduct safety buffer and existing reservations before advertising stock.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M20.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Catalogue editor"]) --> S0["Map SKUs"]
    S0 --> S1["Publish price and availability"]
    S1 --> S2["Refresh stock feeds"]
    S2 --> S3["Withdraw listing"]
    S3 --> R(["Review outcome M20.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `e_commerce.channel`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Catalogue editor, Channel manager | Only assigned records and permitted fields |
| `.create`, `.update` | Catalogue editor | New or returned drafts only. System events remain append-only |
| `.submit` | Catalogue editor | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Channel manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped E-Commerce service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Channel manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Channel manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `channel`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, channel_code)`.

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
| `channel_code` | text | Required | Channel code |
| `domain` | text | Required | Domain |
| `currency` | text | Required | Currency |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |

### `listing`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, channel_id, line_no)`.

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
| `channel_id` | uuid | Required | FK → `channel` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `external_sku` | text | Required | External sku |
| `title` | text | Required | Title |
| `price` | decimal(20,4) | Required | Price |
| `published` | boolean | Required | Published |
| `stock_buffer` | decimal(20,6) | Required | Stock buffer |

## Dependencies and acceptance checks

- **References** — [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md), [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md), [E-Commerce · Settlement fees](../E-Commerce/Settlement-fees.md)
- **M20.01-A** — Run the workflow through “Withdraw listing”. Confirm the outcome in the listing errors and stale feeds report and inspect the actor, timestamp and source revision.
- **M20.01-B** — Never publish negative quantity. Deduct safety buffer and existing reservations before advertising stock. Verify the affected records and audit trail after this case.
- **M20.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `e_commerce.channel.approve`. Expect no disclosed record, no business update and a logged denial.
