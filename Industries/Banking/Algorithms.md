# I19 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I19-1 · Do core and settlement totals agree by batch?

**Inputs** — branch, external batch, value date, currency · reference, signed amount, settlement date, status · difference, owner, evidence, disposition.

1. Group confirmed transactions by branch, currency and cutoff.
2. Sum signed movements once per external reference.
3. Subtract verified timing items from the difference.

**Worked case** — Core total 250000 versus settlement 245000 with 3000 confirmed timing leaves 2000 unexplained.

**Exception** — A duplicate settlement reference must not be counted twice or clear another branch. Core banking decisions remain external.

## ALG-I19-2 · Batch match rate

**Method** — Distinct fully matched batch references over received eligible references for a currency and cutoff.

**Independent check** — 48 of 50 references match, or 96 percent. Two require review regardless of aggregate balance.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible batch intake evidence | Hold the affected case. Exclude customer credentials and raw account details |
| Conflict in clearing comparison | Show current and previous values. Do not net different currencies or dates |
| Repeated or disputed suspense resolution | Compare original authority and confirmation. Do not create balancing entries automatically |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
