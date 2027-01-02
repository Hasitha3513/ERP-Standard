<!-- LK ERP submodule design -->
# M22.03 · Reservations

[Inventory overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Allocation clerk** — Check usable stock and maintain the supporting records in `reserved_stock`.
- **Review** — Stock controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Free quantity and expiring holds. Filter by permitted organization, status and date. Drill through to `reservation` and its source evidence.

## Workflow

1. Check usable stock.
2. Allocate eligible lots.
3. Confirm pick.
4. Consume or release hold.

**Business rule** — With 10 usable and 7 reserved reject an additional strict hold for 4. Lock balances for concurrent requests.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M22.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Allocation clerk"]) --> S0["Check usable stock"]
    S0 --> S1["Allocate eligible lots"]
    S1 --> S2["Confirm pick"]
    S2 --> D{"Quantity issued?"}
    D -->|Yes| Y(["Consume issued quantity"])
    D -->|No| N(["Release cancelled quantity"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `inventory.reservation`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Allocation clerk, Stock controller | Only assigned records and permitted fields |
| `.create`, `.update` | Allocation clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Allocation clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Stock controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Inventory service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Stock controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Stock controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `reservation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, reservation_no)`.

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
| `reservation_no` | text | Required | Reservation no |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `warehouse_id` | uuid | Required | FK → [warehouse](../Warehouse/Sites-zones-and-bins.md) |
| `source_ref` | text | Required | Source ref |
| `expires_at` | timestamptz | Optional | Expires at |
| `requested` | decimal(20,6) | Required | Requested |

### `reserved_stock`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, reservation_id, line_no)`.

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
| `reservation_id` | uuid | Required | FK → `reservation` |
| `line_no` | integer | Required | Stable sequence within parent |
| `lot_id` | uuid | Optional | FK → [lot](../Inventory/Lots-serials-and-expiry.md) |
| `bin_id` | uuid | Optional | FK → [bin](../Warehouse/Sites-zones-and-bins.md) |
| `allocated` | decimal(20,6) | Required | Allocated |
| `consumed` | decimal(20,6) | Required | Consumed |
| `released` | decimal(20,6) | Required | Released |

## Dependencies and acceptance checks

- **References** — [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md)
- **Used by** — [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md)
- **M22.03-A** — Run the workflow through “Consume or release hold”. Confirm the outcome in the free quantity and expiring holds report and inspect the actor, timestamp and source revision.
- **M22.03-B** — With 10 usable and 7 reserved reject an additional strict hold for 4. Lock balances for concurrent requests. Verify the affected records and audit trail after this case.
- **M22.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `inventory.reservation.approve`. Expect no disclosed record, no business update and a logged denial.
