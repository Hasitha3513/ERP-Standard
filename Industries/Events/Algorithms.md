# I38 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I38-1 · Are valid tickets within sellable capacity?

**Inputs** — venue, zone, event, sellable capacity · seat reference, cart, expiry, payment · ticket, admission time, cancellation, reentry.

1. Subtract distinct issued active seats and unexpired holds from the sellable allocation.
2. Count admissions using unique valid tickets under the reentry policy.

**Worked case** — 500 sellable places less 430 issued and 25 held leave 45. Two scans of one ticket count once.

**Exception** — Late payment for a released seat requires a fresh allocation or refund review.

## ALG-I38-2 · Attendance conversion

**Method** — Unique valid admissions over active issued tickets after voids.

**Independent check** — 387 admissions from 430 tickets give 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible seat plan evidence | Hold the affected case. Exclude blocked capacity |
| Conflict in ticket hold | Show current and previous values. Prevent concurrent claims on a seat |
| Repeated or disputed entry reconciliation | Compare original authority and confirmation. Do not treat retries as additional attendance |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
