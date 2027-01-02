# I52 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I52-1 · Are occupied area and recoverable costs evidenced?

**Inputs** — building, floor, area, occupation dates · asset, tenant reference, fault, completion · period, eligible cost, area days, charge.

1. Multiply eligible area by covered days per occupant.
2. Divide each weight by total eligible area-days and allocate the cost pool with a rounding reconciliation.

**Worked case** — 100 square metres for 30 days and 200 for 15 both yield 3000 area-days. A 60000 pool allocates 30000 each.

**Exception** — An empty eligible population blocks allocation and requires owner review.

## ALG-I52-2 · Recoverable cost coverage

**Method** — Total verified occupant allocations over the approved recoverable cost pool.

**Independent check** — 57000 assigned against 60000 eligible leaves 3000 or 5 percent unassigned.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible space register evidence | Hold the affected case. Do not include excluded common space twice |
| Conflict in maintenance requests | Show current and previous values. Keep disputed repairs outside common costs |
| Repeated or disputed service allocation | Compare original authority and confirmation. Retain unrecoverable residuals separately |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
