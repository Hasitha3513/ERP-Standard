<!-- LK ERP submodule design -->
# M18.07 · Returns and credit notes

[Sales overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Returns officer** — Authorize return and maintain the supporting records in `return_line`, `credit_note`.
- **Review** — Credit controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Return reasons and unapplied credits. Filter by permitted organization, status and date. Drill through to `sales_return` and its source evidence.

## Workflow

1. Authorize return.
2. Inspect condition.
3. Route stock.
4. Issue linked credit.
5. Apply or refund.

**Business rule** — Allow no more than invoiced quantity less previous returns. Damaged items remain quarantined.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M18.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Returns officer"]) --> S0["Authorize return"]
    S0 --> S1["Inspect condition"]
    S1 --> S2["Route stock"]
    S2 --> S3["Issue linked credit"]
    S3 --> D{"Offset authorized?"}
    D -->|Yes| Y(["Apply credit"])
    D -->|No| N(["Review refund eligibility"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `sales.sales_return`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Returns officer, Credit controller | Only assigned records and permitted fields |
| `.create`, `.update` | Returns officer | New or returned drafts only. System events remain append-only |
| `.submit` | Returns officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Credit controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Sales service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Credit controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Credit controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `sales_return`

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
| `sales_invoice_id` | uuid | Required | FK → [sales_invoice](../Sales/Customer-invoicing.md) |
| `reason` | text | Required | Reason |
| `received_on` | date | Required | Received on |
| `credit_ref` | text | Optional | Credit ref |

### `return_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_return_id, line_no)`.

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
| `sales_return_id` | uuid | Required | FK → `sales_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `invoice_line_id` | uuid | Required | FK → [invoice_line](../Sales/Customer-invoicing.md) |
| `quantity` | decimal(20,6) | Required | Quantity |
| `condition` | text | Required | Condition |
| `disposition` | text | Required | Disposition |
| `credit_amount` | decimal(20,4) | Required | Credit amount |

### `credit_note`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, sales_return_id, line_no)`.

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
| `sales_return_id` | uuid | Required | FK → `sales_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `credit_no` | text | Required | Credit no |
| `issued_on` | date | Required | Issued on |
| `amount` | decimal(20,4) | Required | Amount |
| `journal_id` | uuid | Optional | FK → [journal](../Accounts/Journals-and-reversals.md) |

## Dependencies and acceptance checks

- **References** — [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md)
- **Used by** — No additional direct record links.
- **M18.07-A** — Run the workflow through “Apply or refund”. Confirm the outcome in the return reasons and unapplied credits report and inspect the actor, timestamp and source revision.
- **M18.07-B** — Allow no more than invoiced quantity less previous returns. Damaged items remain quarantined. Verify the affected records and audit trail after this case.
- **M18.07-C** — Repeat a read outside the assigned scope and attempt an unauthorized `sales.sales_return.approve`. Expect no disclosed record, no business update and a logged denial.
