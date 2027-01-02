# I27 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I27-1 · Are all readings on the same basis?

**Inputs** — district, inlet meter, outlet meter, period · connection, verified volume, adjustment, unit · inflow, billed, authorized unbilled, storage change.

1. Subtract metered exports, billed use, authorized unbilled use and net increase in storage from district inflow.
2. Display unresolved residual and missing meters separately.

**Worked case** — 1000 cubic metres in less 750 billed, 100 authorized unbilled and 50 stored leaves 100 unexplained with no exports.

**Exception** — A missing inlet read makes the variance provisional. Do not report a fabricated zero.

## ALG-I27-2 · Unexplained inflow share

**Method** — Unresolved positive residual divided by measured inlet volume for the same period.

**Independent check** — 100 unexplained from 1000 gives 10 percent and warrants review.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible zone register evidence | Hold the affected case. Exclude cross-period readings |
| Conflict in consumption aggregation | Show current and previous values. Separate estimates from actual reads |
| Repeated or disputed district variance | Compare original authority and confirmation. Variance alone cannot prove physical leakage |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
