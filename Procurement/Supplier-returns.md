<!-- LK ERP submodule design -->
# M21.09 · Supplier returns

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Receiving officer** — Identify rejected goods and maintain the supporting records in `vendor_return_item`.
- **Review** — Procurement manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Outstanding replacement and supplier credit. Filter by permitted organization, status and date. Drill through to `supplier_return` and its source evidence.

## Workflow

1. Identify rejected goods.
2. Authorize shipment.
3. Issue stock.
4. Match supplier credit or replacement.

**Business rule** — Previously refused goods never booked into inventory require no additional stock deduction.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M21.09

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Receiving officer"]) --> S0["Identify rejected goods"]
    S0 --> S1["Authorize shipment"]
    S1 --> S2["Issue stock"]
    S2 --> D{"Credit agreed?"}
    D -->|Yes| Y(["Match supplier credit"])
    D -->|No| N(["Verify replacement"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.supplier_return`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Receiving officer, Procurement manager | Only assigned records and permitted fields |
| `.create`, `.update` | Receiving officer | New or returned drafts only. System events remain append-only |
| `.submit` | Receiving officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Procurement manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Procurement manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Procurement manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `supplier_return`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, return_no)`.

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
| `return_no` | text | Required | Return no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `goods_receipt_id` | uuid | Required | FK → [goods_receipt](../Procurement/Goods-receipts.md) |
| `reason` | text | Required | Reason |
| `sent_on` | date | Required | Sent on |

### `vendor_return_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_return_id, line_no)`.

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
| `supplier_return_id` | uuid | Required | FK → `supplier_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `grn_line_id` | uuid | Required | FK → [grn_line](../Procurement/Goods-receipts.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `credit_due` | decimal(20,4) | Required | Credit due |
| `credit_ref` | text | Optional | Credit ref |

## Dependencies and acceptance checks

- **References** — [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — No additional direct record links.
- **M21.09-A** — Run the workflow through “Match supplier credit or replacement”. Confirm the outcome in the outstanding replacement and supplier credit report and inspect the actor, timestamp and source revision.
- **M21.09-B** — Previously refused goods never booked into inventory require no additional stock deduction. Verify the affected records and audit trail after this case.
- **M21.09-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.supplier_return.approve`. Expect no disclosed record, no business update and a logged denial.
