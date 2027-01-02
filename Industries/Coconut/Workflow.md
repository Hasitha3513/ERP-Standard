# I44 · Harvest and grading

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I44-1 · Process a normal case

**Participants.** The harvest supervisor supplies evidence. The trade manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Harvest lots](01-Harvest-lots.md) | Capture full harvested count | estate block, count, date, crew | Exclude prior-day tickets |
| [Grade allocation](02-Grade-allocation.md) | Separate sale grades and processing inputs | lot, grade, selected count, rejects | One nut can enter only one disposition |
| [Buyer packing](03-Buyer-packing.md) | Confirm whole packs and residual inventory | grade, pack size, packs, loose count | Retain loose units for the next eligible pack |

**Release decision** — Does every harvested unit have one disposition? Run [ALG-I44-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I44-2 · Resolve an exception

A buyer rejects one grade. Reinspect those units without reclassifying all lots.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Harvest lots** with **Grade allocation** and the existing **Buyer packing** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I44-3 · Correct a completed case

Start from the confirmed **Buyer packing** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **grade yield, loose balance** at the same cutoff. Do not resubmit the entire original case.

## UC-I44-4 · Processing diversion

**Trigger and handling.** A buyer reduces a confirmed packing order. Release the unused grade allocation before transferring eligible units into processing.

**Required outcome.** Reduce saleable count once and record the destination batch. Preserve whole packs, loose units and diverted units separately.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
