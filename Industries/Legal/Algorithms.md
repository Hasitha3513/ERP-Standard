# I39 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I39-1 · Are matter access and charges approved?

**Inputs** — client token, matter, conflict decision, access group · matter, professional, duration, charge category · approved units, agreed rate, expenses, reductions.

1. Sum authorized billable units by professional and effective rate.
2. Add approved disbursements and subtract agreed reductions.
3. Preserve excluded effort separately.

**Worked case** — Three hours at 8000 plus 1500 expenses less 500 approved reduction produce 25000 before tax.

**Exception** — A newly identified conflict restricts access pending authorized review. No automated legal conclusion is made.

## ALG-I39-2 · Fee realization

**Method** — Approved fee after reductions over original eligible fee, excluding pass-through expenses.

**Independent check** — 23500 approved on a 24000 fee equals 97.92 percent rounded.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible matter acceptance evidence | Hold the affected case. Do not expose unrelated matter details |
| Conflict in time recording | Show current and previous values. Restrict privileged descriptions |
| Repeated or disputed fee review | Compare original authority and confirmation. Separate third-party funds from operating fees |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
