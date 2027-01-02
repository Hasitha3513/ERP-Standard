# M36.03 · Checkout and extensions

[Rentals overview](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permissions](../Design/Permissions.md) · [Common controls](../Design/Rules.md)

## Features and responsibilities

- **Rental agent** — Verify recipient. Record the source, business context and supporting details.
- **Rental supervisor** — Update return date. Resolve disputed items with a documented decision.
- **Review queue** — Assets in custody and overdue returns. Show status, owner, affected source and unresolved differences.

## Workflow

1. Verify recipient.
2. Capture condition and meter.
3. Record handover.
4. Assess extension.
5. Update return date.

**Business rule** — An extension requires a fresh availability check and customer acceptance of any revised fee.

## V2 activity · UC-M36.03

[Module map](README.md#process-map) · [Decision controls](../V2/Controls.md)

```mermaid
flowchart TD
    A(["Rental agent"]) --> S0["Verify recipient"]
    S0 --> S1["Capture condition and meter"]
    S1 --> S2["Record handover"]
    S2 --> S3["Assess extension"]
    S3 --> S4["Update return date"]
    S4 --> R(["Review outcome M36.03-A"])
```

## Permissions

Scope — Selected tenant and company, limited to authorized branches and assignments. Permission prefix — `rentals.rental_dispatch`.

| Permission suffix | Authorized role | Limit |
|---|---|---|
| `.read` | Rental agent, Rental supervisor | Assigned records and authorized fields only |
| `.create`, `.update`, `.submit` | Rental agent | Draft or returned work only. Preserve submitted evidence |
| `.approve`, `.return` | Rental supervisor | Independent of preparer. Record reason and revision |
| `.execute` | Scoped Rentals service | Apply the authorized outcome once |
| `.reverse` | Rental supervisor | Request a linked correction where permitted |
| `.export` | Separately authorized Rental supervisor | Recheck scope and redact restricted fields |
| `.delete` | No interactive role | Follow retention and hold requirements |

Record the decision against the submitted revision. A change to the underlying evidence requires a fresh review. Separate field access is required for `rental_dispatch.recipient`.

## Database tables and fields

Proposed logical record definitions for future design review.

### `rental_dispatch`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, dispatch_no)`.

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
| `dispatch_no` | text | Required | Dispatch no |
| `rental_booking_id` | uuid | Required | FK → [rental_booking](../Rentals/Reservations-and-deposits.md) |
| `collected_at` | timestamptz | Required | Collected at |
| `recipient` | text | Required | Recipient · Restricted |

### `rental_meter`

Primary key `(tenant_id, company_id, id)`. Unique `(tenant_id, company_id, rental_dispatch_id, line_no)`.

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
| `rental_dispatch_id` | uuid | Required | FK → `rental_dispatch` |
| `line_no` | integer | Required | Stable sequence within parent |
| `booking_unit_id` | uuid | Required | FK → [booking_unit](../Rentals/Reservations-and-deposits.md) |
| `reading` | decimal(20,6) | Required | Reading |
| `observed_at` | timestamptz | Required | Observed at |
| `condition` | text | Required | Condition |
| `evidence_id` | uuid | Required | FK → [document](../Documents/Attachments-and-versions.md) |
| `event_kind` | text | Required | Checkout, extension or returned reading |

## Dependencies and acceptance checks

- **References** — [booking_unit](../Rentals/Reservations-and-deposits.md), [document](../Documents/Attachments-and-versions.md), [rental_booking](../Rentals/Reservations-and-deposits.md)
- **M36.03-A** — A two-day extension conflicts with another reservation. Preserve the original due date pending resolution.
- **M36.03-B** — Repeat the final action on the same revision. Confirm one outcome in the review queue, with history retained.
- **M36.03-C** — Attempt approval as the preparer and access from outside the assigned scope. Both attempts must fail without changing the record.

## Related workflows

[Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md)
