# I16 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I16-1 · Is the issue within the verified authorization?

**Inputs** — restricted reference, issuer, review state, expiry · product, lot, released units, request reference · authorization, issued units, remaining, receipt.

1. Use only the professional-approved quantity and validity window.
2. Deduct prior confirmed issues and active reservations.
3. Hold any excess or missing evidence for review.

**Worked case** — An approved inventory issue of 12 sealed packs with 7 already issued leaves 5 eligible. A request for 6 is held.

**Exception** — Return disputed goods to quarantine and preserve the original authorization history.

## ALG-I16-2 · Near-expiry stock

**Method** — Sum available units whose verified expiry falls inside the selected warning horizon by SKU.

**Independent check** — Of 40 units in the date window 8 are already quarantined. Report 32 available and 8 held.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible prescription intake evidence | Hold the affected case. Only an authorized professional can clear a hold |
| Conflict in batch issue | Show current and previous values. Exclude expired and recalled stock |
| Repeated or disputed partial fulfilment | Compare original authority and confirmation. No automated substitutions or dosage decisions |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
