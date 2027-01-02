# I29 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I29-1 · Is the return interval verified?

**Inputs** — container, terminal, gate time, condition · agreement, start date, included days, calendar · charge days, band, rate, accepted exceptions.

1. Count eligible days under the agreed calendar and endpoint convention.
2. Subtract included days and approved nonoverlapping waivers.
3. Multiply billable days by the applicable bands.

**Worked case** — For an agreed 9 counted days with 5 free and 1 waived, 3 days at 2000 give 6000.

**Exception** — Conflicting gate evidence keeps the disputed line on hold while other containers reconcile.

## ALG-I29-2 · Average container dwell

**Method** — Total counted custody days divided by completed container stays under the same calendar.

**Independent check** — Stays of 3, 5 and 10 days average 6 days. Open stays require separate ageing.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible container custody evidence | Hold the affected case. Preserve original terminal timestamps |
| Conflict in free time | Show current and previous values. Do not mix terminal and off-site charges |
| Repeated or disputed delay billing | Compare original authority and confirmation. Exclude waived days only once |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
