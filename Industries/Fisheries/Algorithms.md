# I45 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I45-1 · Do auction allocations fit the landing?

**Inputs** — vessel reference, lot, net kg, owner · grade, offer weight, buyer, accepted rate · sold kg, proceeds, agreed fee, seller due.

1. Sum accepted quantities by lot.
2. Multiply each accepted weight by its agreed price.
3. Deduct authorized fees once and return unsold weight to custody.

**Worked case** — 100 kg landed and 80 kg sold at 600 give 48000 gross. A fixed 2000 fee leaves 46000 and 20 kg unsold.

**Exception** — If a buyer withdraws before confirmation, release the allocation without creating a receipt.

## ALG-I45-2 · Auction sell-through

**Method** — Accepted sold weight over landed weight available to auction.

**Independent check** — 80 kg sold from 100 kg gives 80 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible landing receipt evidence | Hold the affected case. Preserve separate owner lots |
| Conflict in auction lots | Show current and previous values. Do not sell more than the eligible weight |
| Repeated or disputed seller settlement | Compare original authority and confirmation. Document fee agreement before deduction |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
