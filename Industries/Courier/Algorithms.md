# I56 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I56-1 · Does each remitted parcel have confirmed collection?

**Inputs** — tracking ID, origin, service class, COD due · parcel, attempt, delivery outcome, recipient proof · parcel, collected, remitted, beneficiary.

1. Group events by tracking ID.
2. Select the confirmed delivery outcome once and sum collected cash less verified remittances.
3. Keep unresolved attempted deliveries separate.

**Worked case** — Ten parcels at 1000 each with eight successful COD collections produce 8000. Remitting 7500 leaves 500 unremitted.

**Exception** — An offline confirmation arriving after a return scan requires investigation before remittance.

## ALG-I56-2 · First-attempt delivery

**Method** — Distinct parcels delivered on attempt one over parcels with an eligible first attempt.

**Independent check** — Eight first-attempt deliveries among ten parcels give 80 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible parcel acceptance evidence | Hold the affected case. Prevent duplicate intake scans |
| Conflict in attempt history | Show current and previous values. Do not mark failed attempts as delivered |
| Repeated or disputed cod remittance | Compare original authority and confirmation. Exclude uncollected returns from seller payout |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
