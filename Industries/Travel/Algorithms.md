# I37 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I37-1 · Can all travellers be accommodated?

**Inputs** — departure, party size, service dates, currency · hotel rooms, transport seats, release date, reference · vendor charges, confirmed guests, shared cost, credits.

1. Convert room capacity to guest places under the approved sharing rule.
2. Take the minimum of seats and lodging capacity for every night.
3. Divide shared cost only by positive confirmed headcount.

**Worked case** — 12 seats and five twin rooms support ten guests. Shared cost 30000 across ten confirmed people is 3000 each.

**Exception** — A hotel withdrawal requires a replacement or approved customer resolution before departure.

## ALG-I37-2 · Departure contribution

**Method** — Verified package sales minus directly attributed supplier costs for the departure.

**Independent check** — Ten guests paying 12000 each against 85000 direct costs yield 35000 before overhead.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible itinerary evidence | Hold the affected case. Separate provisional and confirmed inventory |
| Conflict in supplier allotment | Show current and previous values. Release provisional holds on failure |
| Repeated or disputed departure costing | Compare original authority and confirmation. Use confirmed travellers and comparable currency |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
