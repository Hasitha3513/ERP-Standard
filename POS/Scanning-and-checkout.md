<!-- LK ERP submodule design -->
# M19.02 · Scanning and checkout

[POS overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Scan barcode and maintain the supporting records in `pos_item`, `pos_tax`.
- **Review** — Store manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Basket value and sales by hour. Filter by permitted organization, status and date. Drill through to `pos_sale` and its source evidence.

## Workflow

1. Scan barcode.
2. Resolve price.
3. Apply promotions.
4. Validate basket.
5. Finalize receipt.

**Business rule** — Reject unknown codes and duplicate device sale keys. Require a reason for manual price overrides.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M19.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Scan barcode"]
    S0 --> S1["Resolve price"]
    S1 --> S2["Apply promotions"]
    S2 --> S3["Validate basket"]
    S3 --> S4["Finalize receipt"]
    S4 --> R(["Review outcome M19.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `pos.pos_sale`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cashier, Store manager | Only assigned records and permitted fields |
| `.create`, `.update` | Cashier | New or returned drafts only. System events remain append-only |
| `.submit` | Cashier | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Store manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped POS service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Store manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Store manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

Cashiers operate only on their own open till. A manager authorizes exceptions, price overrides and disputed voids.

## Database tables and fields


### `pos_sale`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, receipt_no)`. Enforce unique device_sale_key per company, including offline replays.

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
| `receipt_no` | text | Required | Receipt no |
| `till_shift_id` | uuid | Required | FK → [till_shift](../POS/Register-shifts.md) |
| `device_sale_key` | text | Required | Device sale key |
| `sold_at` | timestamptz | Required | Sold at |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `gross` | decimal(20,4) | Required | Gross |

### `pos_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_sale_id, line_no)`.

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
| `pos_sale_id` | uuid | Required | FK → `pos_sale` |
| `line_no` | integer | Required | Stable sequence within parent |
| `variant_id` | uuid | Required | FK → [variant](../Master-Data/Products-and-variants.md) |
| `scan_code` | text | Required | Scan code |
| `quantity` | decimal(20,6) | Required | Quantity |
| `price` | decimal(20,4) | Required | Price |
| `discount` | decimal(20,4) | Required | Discount |
| `tax` | decimal(20,4) | Required | Tax |

### `pos_tax`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pos_sale_id, line_no)`.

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
| `pos_sale_id` | uuid | Required | FK → `pos_sale` |
| `line_no` | integer | Required | Stable sequence within parent |
| `pos_item_id` | uuid | Required | FK → `pos_item` |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `taxable_base` | decimal(20,4) | Required | Taxable base |
| `tax` | decimal(20,4) | Required | Tax |

## Dependencies and acceptance checks

- **References** — [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md), [POS · Register shifts](../POS/Register-shifts.md)
- **Used by** — [POS · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md), [POS · Refunds and voids](../POS/Refunds-and-voids.md), [POS · Promotions and loyalty](../POS/Promotions-and-loyalty.md)
- **M19.02-A** — Run the workflow through “Finalize receipt”. Confirm the outcome in the basket value and sales by hour report and inspect the actor, timestamp and source revision.
- **M19.02-B** — Reject unknown codes and duplicate device sale keys. Require a reason for manual price overrides. Verify the affected records and audit trail after this case.
- **M19.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `pos.pos_sale.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[POS · Gift cards and store credits](../POS/Gift-cards-and-store-credits.md)
