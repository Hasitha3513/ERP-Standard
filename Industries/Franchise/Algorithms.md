# I40 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I40-1 · Is the declared base reconciled to agreed sales?

**Inputs** — outlet, brand, territory, rate version · outlet period, accepted sales, exclusions, returns · eligible base, rate, credit, settlement.

1. Under the sample agreement subtract permitted returns and exclusions from reported sales.
2. Multiply the eligible base by the effective rate and deduct approved prior credits.

**Worked case** — 100000 sales less 5000 returns and 15000 exclusions give 80000 eligible. A sample four percent gives 3200.

**Exception** — A late outlet return adjusts the original reporting period through a linked credit.

## ALG-I40-2 · Declaration completeness

**Method** — Outlets with an accepted period statement over active outlets required to report.

**Independent check** — 18 accepted returns across 20 outlets give 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible agreement terms evidence | Hold the affected case. Do not share unrestricted outlet data |
| Conflict in sales declaration | Show current and previous values. Remove duplicate reporting batches |
| Repeated or disputed royalty statement | Compare original authority and confirmation. Keep brand contributions separately documented |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
