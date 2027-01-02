# I57 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I57-1 · Has eligible delivery met the contracted amount?

**Inputs** — campaign, channel, booked units, period · placement, verified units, invalid units, cutoff · contracted units, eligible delivery, replacement, credit.

1. Subtract rejected and duplicate counts using distinct event references.
2. Cap credited delivery at the agreement limit.
3. Remaining commitment is the positive difference after approved replacements.

**Worked case** — 100000 booked impressions and 96000 valid impressions leave 4000. A verified 1500 replacement leaves 2500 outstanding.

**Exception** — An approved monetary credit closes only its specified shortfall and precludes an overlapping replacement.

## ALG-I57-2 · Delivery attainment

**Method** — Verified eligible placements over contracted placements before monetary adjustments.

**Independent check** — 96000 valid against 100000 promised equals 96 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible placement contract evidence | Hold the affected case. Prevent overlapping exclusive slots |
| Conflict in delivery evidence | Show current and previous values. Remove repeated or rejected events |
| Repeated or disputed makegood review | Compare original authority and confirmation. Do not compensate the same shortfall twice |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
