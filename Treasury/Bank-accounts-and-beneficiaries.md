<!-- LK ERP submodule design -->
# M10.01 · Bank accounts and beneficiaries

[Treasury overview](README.md) · [Data rules](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md) · [Scope and audit](../Design/Rules.md)

## Features and responsibilities

- **Treasury clerk** — Register account and maintain the supporting records in `bank_verification`.
- **Review** — Treasurer handles exceptions and controlled decisions within the assigned scope.
- **Report** — Verified beneficiaries and bank register. Filter by permitted organization, status and date. Drill through to `bank_account` and its source evidence.

## Workflow

1. Register account.
2. Verify ownership independently.
3. Map company ledger or beneficiary.
4. Activate.

**Business rule** — A beneficiary change suspends pending releases until reverification. Show masked account digits by default.

The operator owns the request. Route exceptions and policy-controlled decisions to the reviewer. Returned items need a reason and a new revision before resubmission.

## V2 activity · UC-M10.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Treasury clerk"]) --> S0["Register account"]
    S0 --> S1["Verify ownership independently"]
    S1 --> S2["Map company ledger or beneficiary"]
    S2 --> S3["Activate"]
    S3 --> R(["Review outcome M10.01-A"])
```

## Permissions

Scope — Selected tenant and company, narrowed to authorized branches where applicable. Permission prefix — `treasury.bank_account`.

| Permission suffix | Authorized role | Constraint |
|---|---|---|
| `.read` | Treasury clerk, Treasurer | Only assigned records and permitted fields |
| `.create`, `.update` | Treasury clerk | New or returned drafts only. System events remain append-only |
| `.submit` | Treasury clerk | Validate the current revision, then freeze it for review |
| `.approve`, `.return` | Treasurer | Independent review where required. Record reasons for returns |
| `.execute` | Scoped Treasury service | Apply a validated transition once, after any mandatory approvals |
| `.reverse` | Treasurer | Authorize a linked correction where supported. Never rewrite history |
| `.export` | Separately authorized Treasurer | Redact protected fields and audit file access |
| `.delete` | No interactive role | Follow retention and hold procedures |

Restrict the full record to the assigned function. Require explicit field access for `bank_account.account_token`.

Reveal only masked account suffixes to clerks. An authorized verifier may check the protected reference through a separate audited view.

## Database tables and fields


### `bank_account`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, account_code)`.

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
| `account_code` | text | Required | Account code |
| `bank_code` | text | Required | Bank code |
| `branch_code` | text | Required | Branch code |
| `account_token` | text | Required | Account token · Restricted |
| `currency` | text | Required | Currency |
| `owner_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `employee_id` | uuid | Optional | FK → [employee](../HR/Employee-profiles.md) |
| `ledger_id` | uuid | Optional | FK → [gl_account](../Accounts/Chart-of-accounts.md) |

### `bank_verification`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, bank_account_id, line_no)`.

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
| `bank_account_id` | uuid | Required | FK → `bank_account` |
| `line_no` | integer | Required | Stable sequence within parent |
| `revision` | integer | Required | Revision |
| `verified_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `method` | text | Required | Method |
| `evidence_ref` | text | Required | Evidence ref |
| `verified_at` | timestamptz | Required | Verified at |

## Dependencies and acceptance checks

- **References** — [HR · Employee profiles](../HR/Employee-profiles.md), [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md), [Identity · Memberships](../Identity/Memberships.md), [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md)
- **Used by** — [Treasury · Transfers and cheques](../Treasury/Transfers-and-cheques.md), [HR · Employee profiles](../HR/Employee-profiles.md), [Treasury · Payment batches](../Treasury/Payment-batches.md), [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md), [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md)
- **M10.01-A** — Run the workflow through “Activate”. Confirm the outcome in the verified beneficiaries and bank register report and inspect the actor, timestamp and source revision.
- **M10.01-B** — A beneficiary change suspends pending releases until reverification. Show masked account digits by default. Verify the affected records and audit trail after this case.
- **M10.01-C** — Repeat a read outside the assigned scope and attempt an unauthorized `treasury.bank_account.approve`. Expect no disclosed record, no business update and a logged denial.

## Related workflows

[Treasury · Bank guarantees](../Treasury/Bank-guarantees.md) · [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md)
