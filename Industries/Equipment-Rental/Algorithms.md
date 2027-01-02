# I50 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I50-1 · Are meter evidence and charge approvals complete?

**Inputs** — asset, checkout, expected return, buffer · dispatch, initial reading, final reading, included hours · deposit, usage fee, approved damage, refund.

1. Subtract verified checkout reading from return reading.
2. Apply excess-hour rate only above included hours.
3. Deduct approved charges from deposit and show any residual amount due separately.

**Worked case** — Start 120 hours and return 132 with 10 included. At 500 per extra hour, apply 1000 against a 5000 deposit and refund 4000 assuming no other charges.

**Exception** — A disputed damage amount remains outside final confirmed charges until independently reviewed.

## ALG-I50-2 · Hire utilization

**Method** — Billed asset hours over available rentable hours excluding blocked maintenance time.

**Independent check** — 120 billed hours over 160 available hours give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible hire window evidence | Hold the affected case. Include inspection time in capacity |
| Conflict in meter handover | Show current and previous values. Flag meter resets for verification |
| Repeated or disputed deposit settlement | Compare original authority and confirmation. Do not release a failed asset from maintenance |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
