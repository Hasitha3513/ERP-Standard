<!-- LK ERP submodule design -->
# M20.03 · Gateway payments and refunds

[E-Commerce overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payment operator** — Create payment intent and maintain the supporting records in `gateway_event`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Gateway transactions and disputed payments. Filter by permitted organization, status and date. Drill through to `gateway_payment` and its source evidence.

## Workflow

1. Create payment intent.
2. Verify callback.
3. Capture funds.
4. Process refund.
5. Reconcile.

**Business rule** — Ignore duplicate events. Late success after hold expiry requires reallocation or refund review.

The operator maintains settings or investigates exceptions. Only the authenticated service writes machine events. Approvals apply to controlled changes and recovery actions.

## V2 activity · UC-M20.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payment operator"]) --> S0["Create payment intent"]
    S0 --> S1["Verify callback"]
    S1 --> S2["Capture funds"]
    S2 --> S3["Process refund"]
    S3 --> S4["Reconcile"]
    S4 --> R(["Review outcome M20.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `e_commerce.gateway_payment`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payment operator, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Payment operator | New or returned drafts only. System events remain append-only |
| `.submit` | Payment operator | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped E-Commerce service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Only the verified gateway adapter records external outcomes. An operator may request a refund but cannot assert settlement.

## Database tables and fields


### `gateway_payment`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payment_key)`.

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
| `payment_key` | text | Required | Payment key |
| `cart_id` | uuid | Required | FK → [cart](../E-Commerce/Cart-and-checkout.md) |
| `gateway` | text | Required | Gateway |
| `currency` | text | Required | Currency |
| `authorized` | decimal(20,4) | Required | Authorized |
| `captured` | decimal(20,4) | Required | Captured |

### `gateway_event`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, gateway_payment_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, gateway_payment_id, external_event`.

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
| `gateway_payment_id` | uuid | Required | FK → `gateway_payment` |
| `line_no` | integer | Required | Stable sequence within parent |
| `external_event` | text | Required | External event |
| `kind` | text | Required | Kind |
| `amount` | decimal(20,4) | Required | Amount |
| `received_at` | timestamptz | Required | Received at |
| `verified` | boolean | Required | Verified |

## Dependencies and acceptance checks

- **References** — [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md)
- **Used by** — No additional direct record links.
- **M20.03-A** — Run the workflow through “Reconcile”. Confirm the outcome in the gateway transactions and disputed payments report and inspect the actor, timestamp and source revision.
- **M20.03-B** — Ignore duplicate events. Late success after hold expiry requires reallocation or refund review. Verify the affected records and audit trail after this case.
- **M20.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `e_commerce.gateway_payment.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[E-Commerce · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md)
