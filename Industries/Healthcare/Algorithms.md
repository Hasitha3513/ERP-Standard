# I11 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I11-1 · Does the allocation match the authorized charge?

**Inputs** — encounter, payer reference, visit type, booking · service reference, approved ceiling, charge, evidence · claim, payer response, patient share, adjustment.

1. Match the payer response to one encounter and service line.
2. Sum authorized payer portion and agreed patient share.
3. Hold any unexplained difference without transferring liability automatically.

**Worked case** — For an 8000 charge with 5000 confirmed payer share and 3000 agreed patient share the split balances. A 4500 remittance leaves 500 for review.

**Exception** — A rejected claim must not generate a duplicate patient invoice or publish restricted encounter details.

## ALG-I11-2 · Remittance completion

**Method** — Confirmed payer receipts over approved payer amounts for the same claim cohort.

**Independent check** — 4500 received against 5000 approved gives 90 percent and leaves 500 under review.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible encounter registration evidence | Hold the affected case. Keep clinical details in the authorized clinical system |
| Conflict in charge authorization | Show current and previous values. Do not infer clinical necessity or approval |
| Repeated or disputed claim remittance | Compare original authority and confirmation. Disputed charges stay in review |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
