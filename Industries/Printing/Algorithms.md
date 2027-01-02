# I33 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I33-1 · Are layout and output within approved limits?

**Inputs** — job, proof version, trim size, client signoff · finished units, impressions per sheet, setup sheets, stock · passed units, rejects, overrun, delivery.

1. Divide required pieces by confirmed pieces per sheet and round up.
2. Add fixed setup sheets once per run.
3. Compare finished good pieces against the accepted order.

**Worked case** — 2500 pieces at eight per sheet require 313 production sheets plus 20 setup sheets, total 333.

**Exception** — A proof revision after release blocks unfinished work until the owner decides on reprinting.

## ALG-I33-2 · Spoilage rate

**Method** — Rejected production sheets over production sheets issued, excluding recorded setup sheets.

**Independent check** — Six rejected among 300 production sheets give 2 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible artwork control evidence | Hold the affected case. Withdraw superseded proofs |
| Conflict in sheet planning | Show current and previous values. Use the approved layout only |
| Repeated or disputed finishing count | Compare original authority and confirmation. Do not bill waste or unapproved excess |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
