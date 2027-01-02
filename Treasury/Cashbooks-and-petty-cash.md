<!-- LK ERP submodule design -->
# M10.02 · Cashbooks and petty cash

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Open float and maintain the supporting records in `cash_entry`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Daily cash position and float variance. Filter by permitted organization, status and date. Drill through to `cashbook` and its source evidence.

## Workflow

1. Open float.
2. Enter receipts and vouchers.
3. Count cash.
4. Investigate variance.
5. Replenish.

**Business rule** — An unsupported shortage remains an exception. Prevent disbursement above available petty cash.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M10.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Open float"]
    S0 --> S1["Enter receipts and vouchers"]
    S1 --> S2["Count cash"]
    S2 --> S3["Investigate variance"]
    S3 --> S4["Replenish"]
    S4 --> R(["Review outcome M10.02-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.cashbook`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Cashier, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Cashier | New or returned drafts only. System events remain append-only |
| `.submit` | Cashier | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Apply inherited classification to linked data and attachments.

## Database tables and fields


### `cashbook`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, book_no)`.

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
| `book_no` | text | Required | Book no |
| `custodian_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `currency` | text | Required | Currency |
| `float_limit` | decimal(20,4) | Required | Float limit |
| `gl_account_id` | uuid | Required | FK → [gl_account](../Accounts/Chart-of-accounts.md) |

### `cash_entry`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, cashbook_id, line_no)`.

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
| `cashbook_id` | uuid | Required | FK → `cashbook` |
| `line_no` | integer | Required | Stable sequence within parent |
| `voucher_no` | text | Required | Voucher no |
| `direction` | text | Required | Direction |
| `amount` | decimal(20,4) | Required | Amount |
| `occurred_at` | timestamptz | Required | Occurred at |
| `receipt_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `purpose` | text | Required | Purpose |

## Dependencies and acceptance checks

- **References** — [Documents · Attachments and versions](../Documents/Attachments-and-versions.md), [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md), [Identity · Memberships](../Identity/Memberships.md)
- **Used by** — No additional direct record links.
- **M10.02-A** — Run the workflow through “Replenish”. Confirm the outcome in the daily cash position and float variance report and inspect the actor, timestamp and source revision.
- **M10.02-B** — An unsupported shortage remains an exception. Prevent disbursement above available petty cash. Verify the affected records and audit trail after this case.
- **M10.02-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.cashbook.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md)
