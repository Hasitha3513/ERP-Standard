<!-- LK ERP submodule design -->
# M21.05 · Purchase orders

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Buyer** — Convert approved request and maintain the supporting records in `po_line`, `order_revision`.
- **Review** — Procurement manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Outstanding orders and price variance. Filter by permitted organization, status and date. Drill through to `purchase_order` and its source evidence.

## Workflow

1. Convert approved request.
2. Compare contract prices.
3. Reserve budget.
4. Approve and send.
5. Track balance.

**Business rule** — Material quantity or price changes require a new authorized revision. Preserve previously accepted quantities.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.05

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Buyer"]) --> S0["Convert approved request"]
    S0 --> S1["Compare contract prices"]
    S1 --> S2["Reserve budget"]
    S2 --> S3["Approve and send"]
    S3 --> S4["Track balance"]
    S4 --> R(["Review outcome M21.05-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.purchase_order`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Buyer, Procurement manager | Only assigned records and permitted fields |
| `.create`, `.update` | Buyer | New or returned drafts only. System events remain append-only |
| `.submit` | Buyer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Procurement manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Procurement manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Procurement manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `purchase_order`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, po_no)`.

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
| `po_no` | text | Required | Po no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `purchase_agreement_id` | uuid | Optional | FK → [purchase_agreement](../Procurement/Purchase-agreements.md) |
| `ordered_on` | date | Required | Ordered on |
| `currency` | text | Required | Currency |
| `terms` | text | Required | Terms |

### `po_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, purchase_order_id, line_no)`.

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
| `purchase_order_id` | uuid | Required | FK → `purchase_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `request_item_id` | uuid | Optional | FK → [request_item](../Procurement/Purchase-requisitions.md) |
| `variant_id` | uuid | Optional | FK → [variant](../Master-Data/Products-and-variants.md) |
| `description` | text | Required | Description |
| `ordered` | decimal(20,6) | Required | Ordered |
| `unit_price` | decimal(20,4) | Required | Unit price |
| `due` | date | Required | Due |

### `order_revision`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, purchase_order_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, purchase_order_id, revision`.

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
| `purchase_order_id` | uuid | Required | FK → `purchase_order` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `reason` | text | Required | Reason |
| `effective_on` | date | Required | Effective on |
| `authorized_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |

## Dependencies and acceptance checks

- **References** — [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md), [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md)
- **Used by** — [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Procurement · Service acceptance](../Procurement/Service-acceptance.md), [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md), [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md), [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md)
- **M21.05-A** — Run the workflow through “Track balance”. Confirm the outcome in the outstanding orders and price variance report and inspect the actor, timestamp and source revision.
- **M21.05-B** — Material quantity or price changes require a new authorized revision. Preserve previously accepted quantities. Verify the affected records and audit trail after this case.
- **M21.05-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.purchase_order.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Portals · Supplier collaboration](../Portals/Supplier-collaboration.md) · [Procurement · Advance payments](../Procurement/Advance-payments.md) · [Sales · Direct shipment](../Sales/Direct-shipment.md)

## Handoff control

Supplier responses are proposed dates and quantities. Publish accepted changes as buyer-controlled revisions. Hold incompatible responses for the buyer without changing physical stock.

See [M37.03 · Supplier collaboration](../Portals/Supplier-collaboration.md).
