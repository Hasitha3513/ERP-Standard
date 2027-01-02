# I20 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I20-1 · Is the proposed payout within approved authority?

**Inputs** — policy reference, incident date, version, claimant token · claim, evidence, authorized amount, prior decision · beneficiary token, release, paid, pending.

1. Use the independently authorized amount.
2. Deduct prior confirmed disbursements and pending reservations.
3. Separate disputed portions from releasable amounts.

**Worked case** — Approval 75000 less 20000 paid and 15000 pending leaves 40000 available for a new instruction.

**Exception** — A revised beneficiary invalidates release approval and needs verification before resubmission.

## ALG-I20-2 · Pending payout exposure

**Method** — Approved amount less settled amount, shown separately from reservations still pending.

**Independent check** — 75000 approved less 20000 paid leaves 55000 total exposure including 15000 pending.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible policy snapshot evidence | Hold the affected case. Never infer eligibility from current status alone |
| Conflict in claim assessment | Show current and previous values. Flag overlapping or duplicate incidents |
| Repeated or disputed settlement control | Compare original authority and confirmation. Exclude unconfirmed payments from new release capacity |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
