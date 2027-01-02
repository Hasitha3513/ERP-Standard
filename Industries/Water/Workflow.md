# I27 · District water accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I27-1 · Process a normal case

**Participants.** The meter analyst supplies evidence. The district manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Zone register](01-Zone-register.md) | Define a consistent measurement boundary | district, inlet meter, outlet meter, period | Exclude cross-period readings |
| [Consumption aggregation](02-Consumption-aggregation.md) | Normalize verified consumption to one unit | connection, verified volume, adjustment, unit | Separate estimates from actual reads |
| [District variance](03-District-variance.md) | Compare accounted use and supply | inflow, billed, authorized unbilled, storage change | Variance alone cannot prove physical leakage |

**Release decision** — Are all readings on the same basis? Run [ALG-I27-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I27-2 · Resolve an exception

A missing inlet read makes the variance provisional. Do not report a fabricated zero.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Zone register** with **Consumption aggregation** and the existing **District variance** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I27-3 · Correct a completed case

Start from the confirmed **District variance** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unaccounted volume, reading completeness** at the same cutoff. Do not resubmit the entire original case.

## UC-I27-4 · District boundary change

**Trigger and handling.** Two measured districts merge during a reporting month. Freeze effective dates for the old and new inlet, outlet and connection assignments.

**Required outcome.** Combine comparable periods only. A transfer between the old districts must not be treated as new external inflow in the combined report.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
