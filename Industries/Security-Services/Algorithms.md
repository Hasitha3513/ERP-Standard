# I36 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I36-1 · Did staffing meet the requirement throughout?

**Inputs** — client site, shift, required count, qualification · assignment, actual start, actual end, substitute · covered minutes, gaps, agreed rate, exception.

1. Split the shift at each arrival and departure.
2. Count distinct eligible workers per segment.
3. Sum positive shortfall times segment duration.
4. Extra coverage later cannot erase a gap.

**Worked case** — Two people required for eight hours. One works eight and the other seven with no replacement. Shortfall is one person-hour.

**Exception** — Escalate uncovered intervals to the contract owner and preserve approved substitutes.

## ALG-I36-2 · Coverage attainment

**Method** — Eligible staffed person-minutes capped at each interval requirement over required person-minutes.

**Independent check** — 15 effective hours over 16 required give 93.75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible post requirements evidence | Hold the affected case. Exclude expired qualifications |
| Conflict in duty attendance | Show current and previous values. Reject simultaneous assignment at separate sites |
| Repeated or disputed service statement | Compare original authority and confirmation. Keep staff payroll distinct from client billing |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
