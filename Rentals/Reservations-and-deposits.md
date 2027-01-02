# M36.02 · Reservations and deposits

[Rentals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Rental coordinator** — Quote dates. Record the source, business context and supporting details.
- **Rental manager** — Commit reservation. Resolve disputed items with a documented decision.
- **Review queue** — Booking load and outstanding deposits. Show status, owner, affected source and unresolved differences.

## Workflow

1. Quote dates.
2. Place expiring hold.
3. Confirm deposit evidence.
4. Commit reservation.

**Business rule** — Check overlapping bookings including inspection buffer. Keep deposit custody separate from usage charges.

## V2 activity · UC-M36.02

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Rental coordinator"]) --> S0["Quote dates"]
    S0 --> S1["Place expiring hold"]
    S1 --> S2["Confirm deposit evidence"]
    S2 --> S3["Commit reservation"]
    S3 --> R(["Review outcome M36.02-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `rentals.rental_booking`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Rental coordinator, Rental manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Rental coordinator | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Rental manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Rentals service | Apply the authorized outcome once |
| `.reverse` | Rental manager | Request a linked correction where permitted |
| `.export` | Separately authorized Rental manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `rental_booking`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, booking_no)`.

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
| `booking_no` | text | Required | Booking no |
| `party_id` | uuid | Required | FK → [party](../Master-Data/Parties-and-addresses.md) |
| `pickup` | timestamptz | Required | Pickup |
| `expected_return` | timestamptz | Required | Expected return |
| `deposit_due` | decimal(20,4) | Required | Deposit due |

### `booking_unit`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, rental_booking_id, line_no)`.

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
| `rental_booking_id` | uuid | Required | FK → `rental_booking` |
| `line_no` | integer | Required | Stable sequence within parent |
| `rental_item_id` | uuid | Required | FK → [rental_item](../Rentals/Rental-pool-and-rates.md) |
| `rental_rate_id` | uuid | Required | FK → [rental_rate](../Rentals/Rental-pool-and-rates.md) |
| `hold_until` | timestamptz | Required | Hold until |
| `deposit_ref` | text | Optional | Deposit ref |
| `deposit_allocated` | decimal(20,4) | Required | Verified deposit amount attributed to this unit |

## Dependencies and acceptance checks

- **References** — [party](../Master-Data/Parties-and-addresses.md), [rental_item](../Rentals/Rental-pool-and-rates.md), [rental_rate](../Rentals/Rental-pool-and-rates.md)
- **M36.02-A** — Two customers request one serial for overlapping days. Confirm at most one and release the expired hold.
- **M36.02-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M36.02-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Rentals · Checkout and extensions](../Rentals/Checkout-and-extensions.md) · [Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md)
