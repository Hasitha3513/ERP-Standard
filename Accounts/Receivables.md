<!-- LK ERP submodule design -->
# M08.03 · Receivables

[Accounts overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **AR officer** — Open customer balance and maintain the supporting records in `ar_allocation`.
- **Review** — Credit controller handles exceptions and controlled decisions within the assigned scope.
- **Report** — Customer statements and overdue buckets. Filter by permitted organization, status and date. Drill through to `receivable` and its source evidence.

## Workflow

1. Open customer balance.
2. Match receipt.
3. Apply credit.
4. Age remaining amount.
5. Resolve disputes.

**Business rule** — Lock open items during allocation. Keep overpayment unapplied rather than creating a negative invoice balance.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M08.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["AR officer"]) --> S0["Open customer balance"]
    S0 --> S1["Match receipt"]
    S1 --> S2["Apply credit"]
    S2 --> S3["Age remaining amount"]
    S3 --> S4["Resolve disputes"]
    S4 --> R(["Review outcome M08.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `accounts.receivable`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | AR officer, Credit controller | Only assigned records and permitted fields |
| `.create`, `.update` | AR officer | New or returned drafts only. System events remain append-only |
| `.submit` | AR officer | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Credit controller | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Accounts service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Credit controller | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Credit controller | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Apply inherited classification to linked data and attachments.

## Database tables and fields


### `receivable`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, open_item_no)`.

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
| `open_item_no` | text | Required | Open item no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `invoice_id` | uuid | Optional | FK → [sales_invoice](../Sales/Customer-invoicing.md) |
| `due` | date | Required | Due |
| `original` | decimal(20,4) | Required | Original |
| `currency` | text | Required | Currency |
| `journal_id` | uuid | Required | FK → [journal](../Accounts/Journals-and-reversals.md) |

### `ar_allocation`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, receivable_id, line_no)`.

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
| `receivable_id` | uuid | Required | FK → `receivable` |
| `line_no` | integer | Required | Stable sequence within parent |
| `receipt_ref` | text | Required | Receipt ref |
| `applied_on` | date | Required | Applied on |
| `amount` | decimal(20,4) | Required | Amount |
| `discount` | decimal(20,4) | Required | Discount |
| `fx_delta` | decimal(20,4) | Required | Fx delta |

## Dependencies and acceptance checks

- **References** — [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md), [Sales · Customer invoicing](../Sales/Customer-invoicing.md)
- **Used by** — No additional direct record links.
- **M08.03-A** — Run the workflow through “Resolve disputes”. Confirm the outcome in the customer statements and overdue buckets report and inspect the actor, timestamp and source revision.
- **M08.03-B** — Lock open items during allocation. Keep overpayment unapplied rather than creating a negative invoice balance. Verify the affected records and audit trail after this case.
- **M08.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `accounts.receivable.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Accounts · Collections and payment promises](../Accounts/Collections-and-payment-promises.md) · [Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) · [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md)

## Handoff control

AR allocation owns the reduction in open balance. A receipt match from Treasury confirms that same allocation. Identify unapplied funds separately and never post the same cash twice.

See [M10.08 · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md).
