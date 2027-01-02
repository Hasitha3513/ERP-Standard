<!-- LK ERP submodule design -->
# M18.06 · Customer invoicing

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Billing clerk** — Select billable sources and maintain the supporting records in `invoice_line`, `invoice_tax`.
- **Review** — Finance manager handles exceptions and controlled decisions within the assigned scope.
- **Report** — Sales register and unbilled delivery. Filter by permitted organization, status and date. Drill through to `sales_invoice` and its source evidence.

## Workflow

1. Select billable sources.
2. Validate tax.
3. Finalize invoice number.
4. Post journal.
5. Open receivable.

**Business rule** — Lock billable quantities during finalization. Services require acceptance or contract billing evidence when no dispatch exists.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M18.06

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Billing clerk"]) --> S0["Select billable sources"]
    S0 --> S1["Validate tax"]
    S1 --> S2["Finalize invoice number"]
    S2 --> S3["Post journal"]
    S3 --> S4["Open receivable"]
    S4 --> R(["Review outcome M18.06-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.sales_invoice`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Billing clerk, Finance manager | Only assigned records and permitted fields |
| `.create`, `.update` | Billing clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Billing clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Finance manager | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Finance manager | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Finance manager | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `sales_invoice`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, invoice_no)`.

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
| `invoice_no` | text | Required | Invoice no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `sales_order_id` | uuid | Optional | FK → [sales_order](../Sales/Orders-and-backorders.md) |
| `issued` | date | Required | Issued |
| `due` | date | Required | Due |
| `currency` | text | Required | Currency |
| `net` | decimal(20,4) | Required | Net |
| `tax` | decimal(20,4) | Required | Tax |
| `total` | decimal(20,4) | Required | Total |

### `invoice_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_invoice_id, line_no)`.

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
| `sales_invoice_id` | uuid | Required | FK → `sales_invoice` |
| `line_no` | integer | Required | Stable sequence within parent |
| `fulfilment_line_id` | uuid | Optional | FK → [fulfilment_line](../Sales/Fulfilment-and-delivery.md) |
| `variant_id` | uuid | Optional | FK → [variant](../Master-Data/Products-and-variants.md) |
| `description` | text | Required | Description |
| `quantity` | decimal(20,6) | Required | Quantity |
| `price` | decimal(20,4) | Required | Price |
| `tax` | decimal(20,4) | Required | Tax |
| `cycle_charge_id` | uuid | Optional | FK → [cycle_charge](../Contract-Billing/Recurring-invoices-and-proration.md) |

### `invoice_tax`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_invoice_id, line_no)`. Also enforce uniqueness on `tenant_id, company_id, sales_invoice_id, invoice_line_id, tax_rule_id`.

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
| `sales_invoice_id` | uuid | Required | FK → `sales_invoice` |
| `line_no` | integer | Required | Stable sequence within parent |
| `invoice_line_id` | uuid | Required | FK → `invoice_line` |
| `tax_rule_id` | uuid | Required | FK → [tax_rule](../Tax/Registrations-and-tax-rules.md) |
| `basis` | decimal(20,4) | Required | Basis |
| `amount` | decimal(20,4) | Required | Amount |

## Dependencies and acceptance checks

- **References** — [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Master-Data · Products and variants](../Master-Data/Products-and-variants.md), [Sales · Orders and backorders](../Sales/Orders-and-backorders.md), [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md)
- **Used by** — [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md), [Accounts · Receivables](../Accounts/Receivables.md), [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md), [Service · Parts and service billing](../Service/Parts-and-service-billing.md)
- **M18.06-A** — Run the workflow through “Open receivable”. Confirm the outcome in the sales register and unbilled delivery report and inspect the actor, timestamp and source revision.
- **M18.06-B** — Lock billable quantities during finalization. Services require acceptance or contract billing evidence when no dispatch exists. Verify the affected records and audit trail after this case.
- **M18.06-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.sales_invoice.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) · [Sales · Commissions and rebates](../Sales/Commissions-and-rebates.md)

## Handoff control

Select one billable source for each line. For recurring service charges, retain the source cycle and service period. A delivery line cannot bill that same service again.

See [M38.03 · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md).
