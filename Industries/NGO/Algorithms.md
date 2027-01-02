# I24 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I24-1 · Do assigned shares stay within eligible expenditure?

**Inputs** — donor, restricted purpose, dates, ceiling · invoice, project, donor share, evidence · period, eligible spend, disbursement, balance.

1. Select eligible dated lines.
2. Multiply shared cost by reviewed shares and distribute rounding once.
3. Compare cumulative donor use against each ceiling.

**Worked case** — An eligible 50000 invoice split 60 and 40 percent allocates 30000 and 20000. Another allocation on the same line would exceed the source.

**Exception** — An unsupported expense stays outside the donor claim until resolved and retains its original accounting entry.

## ALG-I24-2 · Eligible spend ratio

**Method** — Documented eligible expense divided by approved grant ceiling for that grant only.

**Independent check** — 30000 assigned against a 120000 award gives 25 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible grant terms evidence | Hold the affected case. Exclude unsupported dates |
| Conflict in cost attribution | Show current and previous values. Prevent reporting one cost twice |
| Repeated or disputed donor report | Compare original authority and confirmation. Separate committed costs from paid costs |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
