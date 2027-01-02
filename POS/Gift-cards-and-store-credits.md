# M19.07 · Gift cards and store credits

[POS overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Cashier** — Issue authorized value. Record the source, business context and supporting details.
- **Store manager** — Reconcile unused value. Resolve disputed items with a documented decision.
- **Review queue** — Outstanding stored value and redemption history. Show status, owner, affected source and unresolved differences.

## Workflow

1. Issue authorized value.
2. Confirm payment.
3. Redeem partially.
4. Handle returns.
5. Reconcile unused value.

**Business rule** — Prevent simultaneous over-redemption. The payment voucher reference must identify the same movement.

## V2 activity · UC-M19.07

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Cashier"]) --> S0["Issue authorized value"]
    S0 --> S1["Confirm payment"]
    S1 --> S2["Redeem partially"]
    S2 --> S3["Handle returns"]
    S3 --> S4["Reconcile unused value"]
    S4 --> R(["Review outcome M19.07-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `pos.stored_value`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Cashier, Store manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Cashier | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Store manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped POS service | Apply the authorized outcome once |
| `.reverse` | Store manager | Request a linked correction where permitted |
| `.export` | Separately authorized Store manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `stored_value.token`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `stored_value`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, instrument_no)`.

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
| `instrument_no` | text | Required | Instrument no |
| `token` | text | Required | Token · Restricted |
| `issued_on` | date | Required | Issued on |
| `currency` | text | Required | Currency |
| `initial_value` | decimal(20,4) | Required | Initial value |

### `value_movement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, stored_value_id, line_no)`.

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
| `stored_value_id` | uuid | Required | FK → `stored_value` |
| `line_no` | integer | Required | Stable sequence within parent |
| `kind` | text | Required | Kind |
| `pos_sale_id` | uuid | Optional | FK → [pos_sale](../POS/Scanning-and-checkout.md) |
| `source_ref` | text | Required | Scoped source document or external reference |
| `amount` | decimal(20,4) | Required | Amount |
| `balance_after` | decimal(20,4) | Required | Balance after |

## Dependencies and acceptance checks

- **References** — [pos_sale](../POS/Scanning-and-checkout.md)
- **M19.07-A** — Issue 2,000 and redeem 1,200. A second request for 900 fails with 800 remaining.
- **M19.07-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M19.07-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
