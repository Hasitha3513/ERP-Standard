# I21 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I21-1 · Do field receipts match verified handover?

**Inputs** — agreement, instalment, due date, approved amount · device ID, instalment, amount, receipt time · collector, verified deposit, reversal, difference.

1. Deduplicate receipts by device and event.
2. Sum valid cash receipts less approved cash reversals.
3. Compare with verified deposit and outstanding custody.

**Worked case** — Five receipts of 2000 and one authorized 500 return leave 9500 due. A 9000 handover leaves 500 in review.

**Exception** — A delayed sync cannot charge a borrower again or erase a prior receipt.

## ALG-I21-2 · Receipt reconciliation rate

**Method** — Distinct acknowledged collections matched to verified handover over acknowledged collections.

**Independent check** — 19 matched out of 20 give 95 percent by count. Reconcile money independently.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible repayment schedule evidence | Hold the affected case. No automated credit eligibility decisions |
| Conflict in field receipt | Show current and previous values. Retain stable receipt references while offline |
| Repeated or disputed cash handover | Compare original authority and confirmation. Do not hide shortages in customer balances |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
