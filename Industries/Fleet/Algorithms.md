# I53 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I53-1 · Is eligible distance positive and complete?

**Inputs** — registration, driver, assignment, service block · odometer start, end, fuel, route · eligible expense, distance, period, vehicle class.

1. Subtract validated opening from closing odometer per trip.
2. Sum included operating costs and divide by total valid distance for the same trip set.
3. Do not average trip rates.

**Worked case** — 100 km costing 5000 and 300 km costing 9000 give 14000 over 400 km or 35 per km.

**Exception** — A zero-distance repair cost must remain visible in the full cost report even when excluded from trip rates.

## ALG-I53-2 · Fleet availability

**Method** — Eligible vehicle-hours minus nonoverlapping blocked hours, divided by eligible vehicle-hours.

**Independent check** — 40 blocked out of 400 eligible hours leaves 90 percent available.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible vehicle availability evidence | Hold the affected case. An unresolved blocking repair prevents dispatch |
| Conflict in trip log | Show current and previous values. Isolate meter replacements and missing distances |
| Repeated or disputed cost comparison | Compare original authority and confirmation. Exclude missing distance and disclose omitted trips |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
