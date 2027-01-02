# I09 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I09-1 · Are billable hours approved and unused?

**Inputs** — client, period, included hours, rate · consultant, task, approved hours, date · retainer used, extras, disbursements.

1. Group eligible hours by engagement period.
2. Apply remaining retainer hours first.
3. Multiply excess hours by the accepted rate and add approved external costs once.

**Worked case** — Twelve approved hours with ten included, rate 4000 and costs 800 produce 8800 additional fees.

**Exception** — A late time correction after invoicing must create a delta for review.

## ALG-I09-2 · Billable utilization

**Method** — Approved client hours over available staffed hours, with nonworking time excluded consistently.

**Independent check** — 30 client hours over 40 available hours give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible engagement terms evidence | Hold the affected case. Exclude expired allowances |
| Conflict in time approval | Show current and previous values. Reject overlapping approved entries |
| Repeated or disputed fee statement | Compare original authority and confirmation. Do not rebill prior approved time |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
