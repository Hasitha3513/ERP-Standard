<!-- LK ERP submodule design -->
# M21.08 · Supplier bills and matching

[Procurement overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **AP clerk** — Capture supplier invoice and maintain the supporting records in `bill_line`.
- **Review** — AP supervisor handles exceptions and controlled decisions within the assigned scope.
- **Report** — Unmatched bills and receipt accruals. Filter by permitted organization, status and date. Drill through to `supplier_bill` and its source evidence.

## Workflow

1. Capture supplier invoice.
2. Check duplicates.
3. Match order and acceptance.
4. Hold differences.
5. Post approved bill.

**Business rule** — Order 10, accept 8 and bill 10. Hold the invoice until the excess two are resolved under strict matching.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M21.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["AP clerk"]) --> S0["Capture supplier invoice"]
    S0 --> S1["Check duplicates"]
    S1 --> S2["Match order and acceptance"]
    S2 --> S3["Hold differences"]
    S3 --> S4["Post approved bill"]
    S4 --> R(["Review outcome M21.08-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `procurement.supplier_bill`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | AP clerk, AP supervisor | Only assigned records and permitted fields |
| `.create`, `.update` | AP clerk | New or returned drafts only. System events remain append-only |
| `.submit` | AP clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | AP supervisor | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Procurement service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | AP supervisor | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized AP supervisor | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `supplier_bill`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bill_key)`. Enforce unique normalized supplier_ref per company and supplier.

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
| `bill_key` | text | Required | Bill key |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `supplier_ref` | text | Required | Supplier ref |
| `billed_on` | date | Required | Billed on |
| `due` | date | Required | Due |
| `currency` | text | Required | Currency |
| `gross` | decimal(20,4) | Required | Gross |

### `bill_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, supplier_bill_id, line_no)`.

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
| `supplier_bill_id` | uuid | Required | FK → `supplier_bill` |
| `line_no` | integer | Required | Stable sequence within parent |
| `po_line_id` | uuid | Optional | FK → [po_line](../Procurement/Purchase-orders.md) |
| `grn_line_id` | uuid | Optional | FK → [grn_line](../Procurement/Goods-receipts.md) |
| `accepted_service_id` | uuid | Optional | FK → [accepted_service](../Procurement/Service-acceptance.md) |
| `billed` | decimal(20,6) | Required | Billed |
| `price` | decimal(20,4) | Required | Price |
| `tax` | decimal(20,4) | Required | Tax |
| `variance` | decimal(20,4) | Required | Variance |

## Dependencies and acceptance checks

- **References** — [Procurement · Goods receipts](../Procurement/Goods-receipts.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Procurement · Purchase orders](../Procurement/Purchase-orders.md), [Procurement · Service acceptance](../Procurement/Service-acceptance.md)
- **Used by** — [Transport · Carrier freight](../Transport/Carrier-freight.md), [Accounts · Payables](../Accounts/Payables.md)
- **M21.08-A** — Run the workflow through “Post approved bill”. Confirm the outcome in the unmatched bills and receipt accruals report and inspect the actor, timestamp and source revision.
- **M21.08-B** — Order 10, accept 8 and bill 10. Hold the invoice until the excess two are resolved under strict matching. Verify the affected records and audit trail after this case.
- **M21.08-C** — Repeat a read outside the assigned scope and attempt an unauthorized `procurement.supplier_bill.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Procurement · Advance payments](../Procurement/Advance-payments.md)
