# M36.04 · Return inspection and settlement

[Rentals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Returns inspector** — Check serial and accessories. Record the source, business context and supporting details.
- **Finance reviewer** — Refund or collect balance. Resolve disputed items with a documented decision.
- **Review queue** — Open claims and unsettled deposits. Show status, owner, affected source and unresolved differences.

## Workflow

1. Check serial and accessories.
2. Compare condition.
3. Hold damaged items.
4. Approve charges.
5. Refund or collect balance.

**Business rule** — A disputed charge stays separate from confirmed amounts. Restore availability only after release.

## V2 activity · UC-M36.04

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Returns inspector"]) --> S0["Check serial and accessories"]
    S0 --> S1["Compare condition"]
    S1 --> S2["Hold damaged items"]
    S2 --> S3["Approve charges"]
    S3 --> D{"Deposit exceeds charges?"}
    D -->|Yes| Y(["Refund excess"])
    D -->|No| N(["Collect any remaining amount"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `rentals.rental_return`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Returns inspector, Finance reviewer | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Returns inspector | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Finance reviewer | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Rentals service | Apply the authorized outcome once |
| `.reverse` | Finance reviewer | Request a linked correction where permitted |
| `.export` | Separately authorized Finance reviewer | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `rental_return`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, return_no)`.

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
| `return_no` | text | Required | Return no |
| `rental_dispatch_id` | uuid | Required | FK → [rental_dispatch](../Rentals/Checkout-and-extensions.md) |
| `returned_at` | timestamptz | Required | Returned at |
| `inspection_result` | text | Required | Inspection result |
| `condition_evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |

### `rental_settlement`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, rental_return_id, line_no)`.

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
| `rental_return_id` | uuid | Required | FK → `rental_return` |
| `line_no` | integer | Required | Stable sequence within parent |
| `booking_unit_id` | uuid | Required | FK → [booking_unit](../Rentals/Reservations-and-deposits.md) |
| `usage_charge` | decimal(20,4) | Required | Usage charge |
| `damage_charge` | decimal(20,4) | Required | Damage charge |
| `deposit_applied` | decimal(20,4) | Required | Deposit applied |
| `refund` | decimal(20,4) | Required | Refund |
| `evidence_id` | uuid | Optional | FK → [document](../Documents/Attachments-and-versions.md) |
| `amount_due` | decimal(20,4) | Required | Unpaid amount after application of deposit and payments |

## Dependencies and acceptance checks

- **References** — [booking_unit](../Rentals/Reservations-and-deposits.md), [document](../Documents/Attachments-and-versions.md), [rental_dispatch](../Rentals/Checkout-and-extensions.md)
- **M36.04-A** — Of a 5,000 deposit, apply 1,200 of approved charges and refund 3,800. A failed inspection still blocks hire.
- **M36.04-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M36.04-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.
