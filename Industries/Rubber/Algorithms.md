# I43 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I43-1 · Does each lot have a verified measurement?

**Inputs** — grower, batch, wet mass, container tare · lot, approved fraction, certificate, revision · net mass, equivalent mass, rate, adjustment.

1. Multiply each lot net mass by its approved fraction before summing.
2. Use total equivalent mass divided by total net mass for a weighted average.

**Worked case** — 100 kg at 30 percent and 200 kg at 45 percent give 120 kg equivalent and weighted fraction 40 percent.

**Exception** — A replacement certificate requires a linked recalculation and independent review before settlement.

## ALG-I43-2 · Certificate completeness

**Method** — Lots with approved current evidence over lots submitted for settlement.

**Independent check** — Nine approved certificates for ten lots give 90 percent. Hold the unmatched lot.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible grower receipt evidence | Hold the affected case. Never use gross container weight as eligible mass |
| Conflict in quality evidence | Show current and previous values. Do not estimate a missing quality fraction |
| Repeated or disputed settlement weight | Compare original authority and confirmation. Keep physical and commercial units separate |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
