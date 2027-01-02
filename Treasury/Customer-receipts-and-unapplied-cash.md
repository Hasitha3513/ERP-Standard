# M10.08 · Customer receipts and unapplied cash

[Treasury overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Cash application officer** — Identify receipt. Record the source, business context and supporting details.
- **Treasury supervisor** — Resolve residuals. Resolve disputed items with a documented decision.
- **Review queue** — Unidentified receipts and unapplied balance. Show status, owner, affected source and unresolved differences.

## Workflow

1. Identify receipt.
2. Check duplicates.
3. Match payer.
4. Allocate across balances.
5. Resolve residuals.

**Business rule** — Require one cash channel. A receipt match confirms the same AR allocation and cannot post a second receipt.

## V2 activity · UC-M10.08

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cash application officer"]) --> S0["Identify receipt"]
    S0 --> S1["Check duplicates"]
    S1 --> S2["Match payer"]
    S2 --> S3["Allocate across balances"]
    S3 --> S4["Resolve residuals"]
    S4 --> R(["Review outcome M10.08-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `treasury.customer_receipt`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Cash application officer, Treasury supervisor | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Cash application officer | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Treasury supervisor | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Treasury service | Apply the authorized outcome once |
| `.reverse` | Treasury supervisor | Request a linked correction where permitted |
| `.export` | Separately authorized Treasury supervisor | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Cashiers record collection evidence. Only an authorized treasury reviewer may reassign confirmed payments.

## Database tables and fields

Proposed logical record definitions for future design review.

### `customer_receipt`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, receipt_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `receipt_no` | text | Required | Receipt no |
| `bank_account_id` | uuid | Optional | FK → [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md) |
| `cashbook_id` | uuid | Optional | FK → [cashbook](../Treasury/Cashbooks-and-petty-cash.md) |
| `received_on` | date | Required | Received on |
| `amount` | decimal(20,4) | Required | Amount |
| `currency` | text | Required | Currency |
| `external_ref` | text | Required | External ref |
| `party_id` | uuid | Optional | FK → [party](../Master-Data/Parties-and-addresses.md) |

### `receipt_match`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, customer_receipt_id, line_no)`.

| Field | Type | Presence | Meaning or reference |
|---|---|---|---|
| `tenant_id` | uuid | Required | Tenant partition |
| `id` | uuid | Required | Immutable identifier |
| `state` | text | Required | Current workflow status |
| `version` | integer | Required | Revision for concurrent updates |
| `created_at` | timestamptz | Required | Created at |
| `created_by` | uuid | Required | Creating principal |
| `updated_at` | timestamptz | Required | Updated at |
| `updated_by` | uuid | Required | Last acting principal |
| `company_id` | uuid | Required | FK → [company](../Master-Data/Companies-and-branches.md) |
| `branch_id` | uuid | Optional | FK → [branch](../Master-Data/Companies-and-branches.md) |
| `customer_receipt_id` | uuid | Required | FK → `customer_receipt` |
| `line_no` | integer | Required | Stable sequence within parent |
| `receivable_id` | uuid | Required | FK → [receivable](../Accounts/Receivables.md) |
| `applied` | decimal(20,4) | Required | Applied |
| `applied_on` | date | Required | Applied on |
| `confirmed_by_id` | uuid | Required | FK → [membership](../Identity/Memberships.md) |
| `ar_allocation_id` | uuid | Optional | FK → [ar_allocation](../Accounts/Receivables.md) |

## Dependencies and acceptance checks

- **References** — [bank_account](../Treasury/Bank-accounts-and-beneficiaries.md), [cashbook](../Treasury/Cashbooks-and-petty-cash.md), [membership](../Identity/Memberships.md), [receivable](../Accounts/Receivables.md)
- **M10.08-A** — 15,000 received against 9,000 and 8,000 clears the first and leaves 2,000 on the second under oldest-first policy.
- **M10.08-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M10.08-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
