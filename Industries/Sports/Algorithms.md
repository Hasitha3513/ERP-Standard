# I48 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I48-1 · Are interval and membership entitlement valid?

**Inputs** — member, active dates, entitlement, freeze · court, start, duration, booking · session, visit reference, included visits, balance.

1. Check membership and intersect booking interval against active reservations.
2. Count distinct completed chargeable sessions in the allowance period.
3. Apply policy for excess visits.

**Worked case** — A plan includes 10 visits. Eight completed plus one cancellation and one repeated scan leave two included visits.

**Exception** — A facility closure releases the reservation and restores any unused credit exactly once.

## ALG-I48-2 · Court utilization

**Method** — Occupied minutes over available court minutes excluding blocked maintenance windows.

**Independent check** — 300 occupied minutes in 480 available gives 62.5 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible membership plan evidence | Hold the affected case. Respect membership suspensions |
| Conflict in court scheduling | Show current and previous values. Reject conflicting exclusive bookings |
| Repeated or disputed attendance credit | Compare original authority and confirmation. Do not charge a cancelled eligible visit |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
