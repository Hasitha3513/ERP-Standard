# I04 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I04-1 · Can each carton meet the exact ratio?

**Inputs** — style, colour, size, ordered units · roll, shade, cut count, bundle · carton, size, passed units, label.

1. For every required size divide passed units by units per carton and round down.
2. The smallest result limits complete cartons.
3. Subtract packed quantities per size.

**Worked case** — For a 2S 4M 2L ratio and 9S 15M 8L, only three cartons fit. Remainders are 3S 3M 2L.

**Exception** — A carton of eight with the wrong size mix must be reopened and rescanned.

## ALG-I04-2 · Fabric utilization

**Method** — Area assigned to accepted cut pieces over usable fabric area issued on the same width basis.

**Independent check** — 72 square metres accepted from 90 usable gives 80 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible buyer matrix evidence | Hold the affected case. Do not pool different buyer revisions |
| Conflict in cut bundles | Show current and previous values. Keep incompatible shades separate |
| Repeated or disputed ratio packing | Compare original authority and confirmation. Only inspected units qualify |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
