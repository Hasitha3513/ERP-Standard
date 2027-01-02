# I02 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I02-1 · Do van stock and cash both reconcile?

**Inputs** — van, SKU, load, route · stop, signed units, receipt, credit · unsold, damaged, carried, cash handed.

1. Subtract signed sales, verified returns and authorized losses from opening plus new loads.
2. Compare with physical carryover.
3. Match cash sales and debtor collections separately to handover.

**Worked case** — Start 10, load 60, sell 44 and return 20. Six remain in the van. At 100 each with 1400 on credit, cash due is 3000.

**Exception** — Missing stock must be investigated even when cash balances.

## ALG-I02-2 · Route collection rate

**Method** — Verified cash handed over divided by cash due from completed stops.

**Independent check** — Of 3000 due, 2700 handed over gives 90 percent. Keep 300 in custody review.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible route allocation evidence | Hold the affected case. Exclude goods allocated to another van |
| Conflict in shop visit | Show current and previous values. Separate credit sales from collected cash |
| Repeated or disputed depot return | Compare original authority and confirmation. Do not treat damaged goods as sales |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
