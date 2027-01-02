# I22 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I22-1 · Are all scheduled obligations and custody decisions resolved?

**Inputs** — asset tag, agreement, dated instalment, party · due line, amount, receipt, residual · inspection, residual decision, closure evidence, handover.

1. Compare each due line against confirmed applications.
2. Sum positive open amounts separately from unapplied credit.
3. Require explicit end-of-term authorization.

**Worked case** — Three due instalments of 10000 with 24000 applied leave 6000 open. A future instalment stays outside current arrears.

**Exception** — An early settlement request needs a reviewed quotation and a separate closure decision.

## ALG-I22-2 · Instalment arrears ratio

**Method** — Overdue amount over scheduled due amount in the agreed period after allocation.

**Independent check** — 6000 overdue against 30000 due gives 20 percent by value.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible asset schedule evidence | Hold the affected case. Verify ownership and custody independently |
| Conflict in payment application | Show current and previous values. Do not invent an allocation priority |
| Repeated or disputed end of term | Compare original authority and confirmation. Payment alone cannot transfer title |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
