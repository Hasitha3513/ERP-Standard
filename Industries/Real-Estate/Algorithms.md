# I18 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I18-1 · Are due milestones and receipts matched?

**Inputs** — project, unit, tenure, blocked dates · buyer, booking expiry, deposit, version · milestone, due amount, receipt, released unit.

1. Sum only certified instalments due as of the cutoff.
2. Deduct allocated receipts and approved credits.
3. Show future commitments and refundable deposits separately.

**Worked case** — Contract 5000000 with 30 percent certified gives 1500000 due. With 1000000 allocated the current shortfall is 500000.

**Exception** — An expired booking with disputed deposit requires review before reallocation.

## ALG-I18-2 · Committed occupancy

**Method** — Confirmed leased unit-days over eligible leasable unit-days, excluding blocked periods.

**Independent check** — 180 leased unit-days out of 240 give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible unit availability evidence | Hold the affected case. Reject overlapping exclusive commitments |
| Conflict in reservation terms | Show current and previous values. Do not recognize a deposit as final handover |
| Repeated or disputed instalment ledger | Compare original authority and confirmation. Prevent duplicate milestone demands |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
