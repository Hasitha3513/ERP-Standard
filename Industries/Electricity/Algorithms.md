# I26 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I26-1 · Are meter continuity and effective rates verified?

**Inputs** — premise, meter serial, multiplier, start reading · meter, reading date, previous, current · period, band width, unit price, consumption.

1. Multiply positive verified reading change by the meter factor.
2. Fill each tariff band in order up to its width.
3. Review unexplained rollover separately.

**Worked case** — Illustrative reading change 150 at factor 1 with first 100 priced at 2 and next 50 at 3 gives 350 before other charges.

**Exception** — A meter swap requires separate verified closing and opening segments before combining usage.

## ALG-I26-2 · Estimated meter share

**Method** — Connections billed from approved estimates divided by active billed connections.

**Independent check** — 15 estimated out of 300 give 5 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible connection register evidence | Hold the affected case. Do not join readings across a replacement |
| Conflict in reading validation | Show current and previous values. Flag unexplained decreases |
| Repeated or disputed tariff bands | Compare original authority and confirmation. Apply each band only to the units inside it |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
