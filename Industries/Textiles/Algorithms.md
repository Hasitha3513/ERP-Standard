# I32 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I32-1 · Are usable metres supported by inspections?

**Inputs** — batch, yarn lot, issue, return · roll, measured length, width, defects · usable length, grade, roll label, customer.

1. Sort defect intervals by start position.
2. Merge overlapping intervals and subtract their combined length from inspected metres.
3. Reject intervals outside the roll.

**Worked case** — On a 100 m roll, defects from 10 to 18 and 15 to 20 cover 10 m together. Usable length is 90 m.

**Exception** — A revised roll measurement requires rechecking allocations already promised.

## ALG-I32-2 · Grade yield

**Method** — Accepted length of selected grade over inspected length, grouped by fabric width.

**Independent check** — 90 m released out of 100 m inspected gives 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible yarn allocation evidence | Hold the affected case. Preserve source lots on splits |
| Conflict in roll inspection | Show current and previous values. Do not count overlapping defects twice |
| Repeated or disputed grade release | Compare original authority and confirmation. Exclude held sections from available stock |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
