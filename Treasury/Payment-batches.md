<!-- LK ERP submodule design -->
# M10.03 · Payment batches

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Payment maker** — Select due items and maintain the supporting records in `payment_line`.
- **Review** — Payment releaser handles exceptions and controlled decisions within the assigned scope.
- **Report** — Bank payment control totals. Filter by permitted organization, status and date. Drill through to `payment_batch` and its source evidence.

## Workflow

1. Select due items.
2. Verify payees.
3. Authorize frozen total.
4. Transmit.
5. Reconcile line outcomes.

**Business rule** — A timeout requires status enquiry before retry. Resubmit only confirmed failed lines and never settled items.

Require independent authorization before financial or stock effects. Lock the approved revision, reject stale requests and correct posted effects through a linked reversal.

## V2 activity · UC-M10.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Payment maker"]) --> S0["Select due items"]
    S0 --> S1["Verify payees"]
    S1 --> S2["Authorize frozen total"]
    S2 --> S3["Transmit"]
    S3 --> S4["Reconcile line outcomes"]
    S4 --> R(["Review outcome M10.03-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.payment_batch`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Payment maker, Payment releaser | Only assigned records and permitted fields |
| `.create`, `.update` | Payment maker | New or returned drafts only. System events remain append-only |
| `.submit` | Payment maker | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Payment releaser | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Payment releaser | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Payment releaser | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

The releaser must independently confirm the frozen batch fingerprint and beneficiary versions. The maker cannot transmit.

## Database tables and fields


### `payment_batch`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, batch_no)`.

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
| `batch_no` | text | Required | Batch no |
| `funding_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `execution_date` | date | Required | Execution date |
| `currency` | text | Required | Currency |
| `total` | decimal(20,4) | Required | Total |

### `payment_line`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, payment_batch_id, line_no)`.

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
| `payment_batch_id` | uuid | Required | FK → `payment_batch` |
| `line_no` | integer | Required | Stable sequence within parent |
| `beneficiary_id` | uuid | Required | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `payable_id` | uuid | Optional | FK → [payable](../Accounts/Payables.md) |
| `source_ref` | text | Required | Source ref |
| `amount` | decimal(20,4) | Required | Amount |
| `provider_ref` | text | Optional | Provider ref |
| `outcome` | text | Required | Outcome |

## Dependencies and acceptance checks

- **References** — [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md), [Accounts · Payables](../Accounts/Payables.md)
- **Used by** — [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md)
- **M10.03-A** — Run the workflow through “Reconcile line outcomes”. Confirm the outcome in the bank payment control totals report and inspect the actor, timestamp and source revision.
- **M10.03-B** — A timeout requires status enquiry before retry. Resubmit only confirmed failed lines and never settled items. Verify the affected records and audit trail after this case.
- **M10.03-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.payment_batch.approve`. Expect no disclosed record, no business update and a logged denial.
