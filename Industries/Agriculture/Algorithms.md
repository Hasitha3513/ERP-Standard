# I08 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I08-1 · Is the full net weight classified?

**Inputs** — block, crop, season, area · ticket, gross kg, tare kg, crew · grade, accepted kg, loss kg, batch.

1. Deduct container tare once.
2. Sum grade quantities and recorded loss for that ticket.
3. Divide accepted grade weight by harvested area only when area is positive.

**Worked case** — 640 kg gross less 40 kg tare gives 600 kg. Grades of 350 and 230 leave 20 kg requiring explanation.

**Exception** — A repeated scale ticket must not create another harvest lot or wage input.

## ALG-I08-2 · Yield per hectare

**Method** — Accepted harvest mass over measured harvested area for one crop cycle.

**Independent check** — 580 kg over two hectares gives 290 kg per hectare.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible crop cycle evidence | Hold the affected case. Do not mix production from different seasons |
| Conflict in weigh ticket | Show current and previous values. Reject tare above gross |
| Repeated or disputed grading | Compare original authority and confirmation. Only approved weight feeds piece earnings |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
