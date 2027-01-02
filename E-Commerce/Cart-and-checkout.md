<!-- LK ERP submodule design -->
# M20.02 · Cart and checkout

[E-Commerce overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Channel operator** — Add items and maintain the supporting records in `cart_item`.
- **Review** — Channel manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Cart abandonment and expired holds. Filter by permitted organization, status and date. Drill through to `cart` and its source evidence.

## Workflow

1. Add items.
2. Calculate shipping.
3. Reserve stock.
4. Confirm current price.
5. Start payment.

**Business rule** — Reprice expired offers with customer confirmation. Expiry releases reservations once.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M20.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Channel operator"]) --> S0["Add items"]
    S0 --> S1["Calculate shipping"]
    S1 --> S2["Reserve stock"]
    S2 --> S3["Confirm current price"]
    S3 --> S4["Start payment"]
    S4 --> R(["Review outcome M20.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `e_commerce.cart`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Channel operator, Channel manager | Only assigned records and permitted fields |
| `.create`, `.update` | Channel operator | New or returned drafts only. System events remain append-only |
| `.submit` | Channel operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Channel manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped E-Commerce service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Channel manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Channel manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cart`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cart_no)`.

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
| `cart_no` | text | Required | Cart no |
| `channel_id` | uuid | Required | FK → [channel](../E-Commerce/Online-catalogue.md) |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `expires_at` | timestamptz | Required | Expires at |
| `currency` | text | Required | Currency |

### `cart_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cart_id, line_no)`.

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
| `cart_id` | uuid | Required | FK → `cart` |
| `line_no` | integer | Required | Stable sequence within parent |
| `listing_id` | uuid | Required | FK → [listing](../E-Commerce/Online-catalogue.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `price` | decimal(20,4) | Required | Price |
| `reservation_id` | uuid | Optional | FK → [reservation](../Inventory/Reservations.md) |

## Dependencies and acceptance checks

- **References** — [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Inventory · Reservations](../Inventory/Reservations.md)
- **Used by** — [E-Commerce · Gateway payments and refunds](../E-Commerce/Gateway-payments-and-refunds.md)
- **M20.02-A** — Run the workflow through “Start payment”. Confirm the outcome in the cart abandonment and expired holds report and inspect the actor, timestamp and source revision.
- **M20.02-B** — Reprice expired offers with customer confirmation. Expiry releases reservations once. Verify the affected records and audit trail after this case.
- **M20.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `e_commerce.cart.approve`. Expect no disclosed record, no business update and a logged denial.
