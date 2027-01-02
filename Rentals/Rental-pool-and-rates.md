# M36.01 · Rental pool and rates

[Rentals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Rental clerk** — Check title and eligibility. Record the source, business context and supporting details.
- **Rental manager** — Publish availability. Resolve disputed items with a documented decision.
- **Review queue** — Rentable units and idle days. Show status, owner, affected source and unresolved differences.

## Workflow

1. Check title and eligibility.
2. Define rate bands.
3. Set turnaround.
4. Publish availability.

**Business rule** — Exclude sold, blocked and unverified assets. Preserve the accepted rate revision.

## V2 activity · UC-M36.01

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Rental clerk"]) --> S0["Check title and eligibility"]
    S0 --> S1["Define rate bands"]
    S1 --> S2["Set turnaround"]
    S2 --> S3["Publish availability"]
    S3 --> R(["Review outcome M36.01-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `rentals.rental_item`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Rental clerk, Rental manager | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Rental clerk | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Rental manager | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Rentals service | Apply the authorized outcome once |
| `.reverse` | Rental manager | Request a linked correction where permitted |
| `.export` | Separately authorized Rental manager | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review.

## Database tables and fields

Proposed logical record definitions for future design review.

### `rental_item`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, pool_no)`.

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
| `pool_no` | text | Required | Pool no |
| `asset_id` | uuid | Required | FK → [asset](../Assets/Capitalization-and-asset-register.md) |
| `serial_id` | uuid | Optional | FK → [serial](../Inventory/Lots-serials-and-expiry.md) |
| `turnaround_hours` | integer | Required | Turnaround hours |

### `rental_rate`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, rental_item_id, line_no)`.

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
| `rental_item_id` | uuid | Required | FK → `rental_item` |
| `line_no` | integer | Required | Stable sequence within parent |
| `starts` | date | Required | Starts |
| `ends` | date | Optional | Ends |
| `time_unit` | text | Required | Time unit |
| `price` | decimal(20,4) | Required | Price |
| `currency` | text | Required | Currency |
| `minimum_units` | decimal(20,6) | Required | Minimum units |

## Dependencies and acceptance checks

- **References** — [asset](../Assets/Capitalization-and-asset-register.md), [serial](../Inventory/Lots-serials-and-expiry.md)
- **M36.01-A** — An asset under repair is absent from free stock even when no customer has booked it.
- **M36.01-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M36.01-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Rentals · Reservations and deposits](../Rentals/Reservations-and-deposits.md)
