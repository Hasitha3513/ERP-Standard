# I07 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I07-1 · Are all room nights and outlet charges accounted for?

**Inputs** — room, arrival, departure, block · stay, night, room charge, outlet reference · business date, deposit, settlement, room status.

1. Count local stay dates from arrival inclusive to departure exclusive.
2. Sum dated room rates and unique transferred charges.
3. Subtract deposits and verified payments.

**Worked case** — Three nights at 9000 plus a 2500 restaurant charge less 10000 deposit leave 19500 due.

**Exception** — A checkout-day extension requires a new availability check before extending the stay.

## ALG-I07-2 · Room occupancy

**Method** — Occupied room nights over sellable room nights using one cutoff policy.

**Independent check** — A 20-room hotel over two nights with four blocked room nights and 27 occupied has 75 percent occupancy.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible room inventory evidence | Hold the affected case. Exclude out-of-service rooms |
| Conflict in guest folio | Show current and previous values. Never collect a transferred charge twice |
| Repeated or disputed night audit | Compare original authority and confirmation. Keep unsettled late charges visible |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
