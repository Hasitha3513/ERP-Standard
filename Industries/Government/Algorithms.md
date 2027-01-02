# I23 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I23-1 · Is funding authorized for this purpose and period?

**Inputs** — fund, programme, fiscal period, authorized limit · request, supplier award, reserved amount, expiry · actual, outstanding commitment, release, purpose.

1. Calculate headroom as approved appropriation plus signed changes less posted spending and active unconsumed commitments.
2. Convert a commitment to actual only once.

**Worked case** — Limit 1000000 less 650000 spent and 150000 open leaves 200000. Posting 50000 from the commitment leaves headroom unchanged.

**Exception** — A request exceeding authority remains pending a formally recorded budget decision.

## ALG-I23-2 · Budget utilization

**Method** — Posted eligible spending over effective authority. Show unconsumed commitments as a separate percentage.

**Independent check** — 650000 spent against 1000000 gives 65 percent spent. Including 150000 commitments gives 80 percent used or reserved.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible appropriation evidence | Hold the affected case. Do not borrow another programme balance implicitly |
| Conflict in commitment control | Show current and previous values. Preserve tender evidence and conflict review |
| Repeated or disputed expenditure return | Compare original authority and confirmation. Exclude released commitments from open totals |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
