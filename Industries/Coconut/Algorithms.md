# I44 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I44-1 · Does every harvested unit have one disposition?

**Inputs** — estate block, count, date, crew · lot, grade, selected count, rejects · grade, pack size, packs, loose count.

1. Sum graded, processing and rejected counts and compare to intake.
2. Divide each eligible grade by pack size using whole packs and remainder.

**Worked case** — 1200 collected less 100 rejected and 200 routed for processing leave 900 saleable. Packs of 40 give 22 full packs and 20 loose nuts.

**Exception** — A buyer rejects one grade. Reinspect those units without reclassifying all lots.

## ALG-I44-2 · Whole-pack utilization

**Method** — Units packed into complete approved packs divided by saleable units.

**Independent check** — 880 packed from 900 saleable gives 97.78 percent rounded.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible harvest lots evidence | Hold the affected case. Exclude prior-day tickets |
| Conflict in grade allocation | Show current and previous values. One nut can enter only one disposition |
| Repeated or disputed buyer packing | Compare original authority and confirmation. Retain loose units for the next eligible pack |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
