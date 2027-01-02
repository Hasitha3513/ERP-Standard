# I51 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I51-1 · Is each billable interval unique and supported?

**Inputs** — agreement, rate, start, end · service window, suspension, restart, reason · interval, eligible days, excess units, invoice.

1. Clip pauses to the period and merge overlaps.
2. Multiply base fee by active days divided by days in the billing period.
3. Add excess verified usage at the contracted rate.

**Worked case** — A 3000 fee over 30 days with five distinct paused days becomes 2500. Twenty excess units at 2 add 40.

**Exception** — Backdated cancellation after issue needs a linked credit rather than editing the issued bill.

## ALG-I51-2 · Renewal rate

**Method** — Agreements renewed divided by agreements reaching a renewal decision in the cohort.

**Independent check** — 18 renewed from 24 eligible agreements give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible service periods evidence | Hold the affected case. Keep tenant fees separate from provider charges |
| Conflict in pause accounting | Show current and previous values. Do not subtract the same date twice |
| Repeated or disputed charge run | Compare original authority and confirmation. Do not charge an interval twice |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
