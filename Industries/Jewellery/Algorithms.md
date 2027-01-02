# I35 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I35-1 · Is all issued metal accounted for?

**Inputs** — lot, declared grade, gross weight, owner · job, issued weight, stone weight, return reference · finished metal, recoverable scrap, residual, approval.

1. Within one grade and owner subtract returned metal, verified finished metal and recoverable scrap from issued mass.
2. Normalize weight units first.

**Worked case** — Issue 50 g and account for 42 g finished, 5 g scrap and 2 g returned. One gram remains unexplained.

**Exception** — A discrepancy cannot be silently converted into a sale or approved loss.

## ALG-I35-2 · Custody variance rate

**Method** — Unexplained metal mass divided by issued mass within the same grade and owner.

**Independent check** — One gram outstanding over 50 issued gives 2 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible metal intake evidence | Hold the affected case. Do not combine incompatible grades |
| Conflict in artisan issue | Show current and previous values. Exclude stones from metal-only comparison |
| Repeated or disputed weight reconciliation | Compare original authority and confirmation. Investigate unexplained differences |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
