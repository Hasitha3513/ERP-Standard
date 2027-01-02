# I32 · Fabric roll accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I32-1 · Process a normal case

**Participants.** The production clerk supplies evidence. The mill supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Yarn allocation](01-Yarn-allocation.md) | Track material by production batch | batch, yarn lot, issue, return | Preserve source lots on splits |
| [Roll inspection](02-Roll-inspection.md) | Record defect intervals | roll, measured length, width, defects | Do not count overlapping defects twice |
| [Grade release](03-Grade-release.md) | Release conforming length by grade | usable length, grade, roll label, customer | Exclude held sections from available stock |

**Release decision** — Are usable metres supported by inspections? Run [ALG-I32-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I32-2 · Resolve an exception

A revised roll measurement requires rechecking allocations already promised.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Yarn allocation** with **Roll inspection** and the existing **Grade release** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I32-3 · Correct a completed case

Start from the confirmed **Grade release** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **usable metres, grade yield** at the same cutoff. Do not resubmit the entire original case.

## UC-I32-4 · Roll splitting

**Trigger and handling.** Split a parent roll at a known position and assign distinct child labels. Translate existing defect positions into each child's coordinates.

**Required outcome.** Reconcile child lengths to the parent less authorized trimming. A defect crossing the cut boundary must be split without duplicating its length.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
