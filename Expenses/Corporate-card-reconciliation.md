# M13.04 · Corporate card reconciliation

[Expenses overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Cardholder** — Import masked transactions. Record the source, business context and supporting details.
- **Expense reviewer** — Reconcile company payment. Resolve disputed items with a documented decision.
- **Review queue** — Unmatched card lines and personal recoveries. Show status, owner, affected source and unresolved differences.

## Workflow

1. Import masked transactions.
2. Match claim receipts.
3. Classify personal use.
4. Dispute exceptions.
5. Reconcile company payment.

**Business rule** — Company-paid costs cannot generate another employee reimbursement. Restrict transaction descriptions.

## V2 activity · UC-M13.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cardholder"]) --> S0["Import masked transactions"]
    S0 --> S1["Match claim receipts"]
    S1 --> S2["Classify personal use"]
    S2 --> S3["Dispute exceptions"]
    S3 --> S4["Reconcile company payment"]
    S4 --> R(["Review outcome M13.04-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `expenses.card_statement`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Cardholder, Expense reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Cardholder | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Expense reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Expenses service | Apply the authorized outcome once |
| `.reverse` | Expense reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Expense reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `card_statement.card_token`, `card_transaction.merchant`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `card_statement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, statement_no)`.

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
| `statement_no` | text | Required | Statement no |
| `card_token` | text | Required | Card token · Restricted |
| `employment_id` | uuid | Required | FK → [employment](../HR/Contracts-and-appointments.md) |
| `closing_date` | date | Required | Closing date |

### `card_transaction`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, card_statement_id, line_no)`.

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
| `card_statement_id` | uuid | Required | FK → `card_statement` |
| `line_no` | integer | Required | Stable sequence within parent |
| `provider_ref` | text | Required | Provider ref |
| `merchant` | text | Required | Merchant · Restricted |
| `amount` | decimal(20,4) | Required | Amount |
| `currency` | text | Required | Currency |
| `expense_item_id` | uuid | Optional | FK → [expense_item](../Expenses/Receipts-and-mileage-claims.md) |
| `disputed` | boolean | Required | Disputed |

## Dependencies and acceptance checks

- **References** — [employment](../HR/Contracts-and-appointments.md), [expense_item](../Expenses/Receipts-and-mileage-claims.md)
- **M13.04-A** — One 1,200 corporate card meal appears in a cash claim. Match evidence and suppress the duplicate payment.
- **M13.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M13.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
