# I10 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I10-1 · Is the payer authorized for every selected balance?

**Inputs** — student reference, guardian, cohort, year · class, term, attendance, assessment · learner, charge, concession, payer.

1. Reduce each fee by approved concessions.
2. Apply payment according to explicit payer instructions up to each open balance.
3. Preserve any unmatched remainder.

**Worked case** — Two siblings owe 5000 and 4000. A 1000 concession for the second and a 7000 payment allocated oldest first leave 1000 on the second.

**Exception** — An unverified guardian cannot download attendance or financial statements.

## ALG-I10-2 · Attendance rate

**Method** — Present learner sessions divided by eligible scheduled sessions, excluding cancelled classes.

**Independent check** — 18 present sessions out of 20 scheduled eligible sessions give 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible admissions evidence | Hold the affected case. Do not expose sibling records through shared contacts |
| Conflict in class and assessment | Show current and previous values. Missing marks must stay distinct from zero |
| Repeated or disputed fee allocation | Compare original authority and confirmation. Keep learner balances separate |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
