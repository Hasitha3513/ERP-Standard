# I41 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I41-1 · Do allocations equal the approved pool?

**Inputs** — member, membership dates, class, status · member, transaction, eligible value, return · pool, eligible weight, share, balance.

1. Sum positive eligible activity under the approved policy.
2. Allocate each member a fraction of the authorized pool proportional to that activity.
3. Distribute residual minor units by stable member order.

**Worked case** — Net activity of 30000 and 70000 against a 5000 pool gives 1500 and 3500.

**Exception** — A disputed transaction triggers a revised review before any release of affected amounts.

## ALG-I41-2 · Participation rate

**Method** — Distinct members with eligible activity over members entitled to participate.

**Independent check** — 150 active participants among 200 eligible give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible member register evidence | Hold the affected case. Exclude ineligible periods from participation |
| Conflict in trading record | Show current and previous values. Keep member shares separate from trade |
| Repeated or disputed approved allocation | Compare original authority and confirmation. Do not distribute when total eligible activity is zero |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
