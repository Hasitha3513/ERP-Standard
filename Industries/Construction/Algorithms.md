# I06 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I06-1 · Is cumulative work within the revised ceiling?

**Inputs** — BOQ, quantity, agreed rate, site · period, cumulative work, signed change · certificate, retention, release evidence.

1. Subtract previously certified cumulative value from the current certificate.
2. Apply the agreed retention percentage only to the eligible increment and honor any remaining cap.

**Worked case** — From 400000 to 550000 the increment is 150000. With illustrative five percent retention and sufficient cap, hold 7500 and bill 142500 currently due.

**Exception** — Revised measurement below an earlier certificate requires a linked correction.

## ALG-I06-2 · Remaining retention

**Method** — Opening holdback plus newly withheld amounts less authorized releases.

**Independent check** — Opening 30000 plus 7500 less 10000 released leaves 27500.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible site baseline evidence | Hold the affected case. Do not include pending variations |
| Conflict in progress measurement | Show current and previous values. Flag decreases for correction review |
| Repeated or disputed retention release | Compare original authority and confirmation. Keep unpaid retention separate from due cash |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
