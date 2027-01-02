# I08 · Field harvest

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I08-1 · Process a normal case

**Participants.** The field clerk supplies evidence. The estate manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Crop cycle](01-Crop-cycle.md) | Assign field work to a growing cycle | block, crop, season, area | Do not mix production from different seasons |
| [Weigh ticket](02-Weigh-ticket.md) | Calculate collected net weight | ticket, gross kg, tare kg, crew | Reject tare above gross |
| [Grading](03-Grading.md) | Reconcile saleable weight with intake | grade, accepted kg, loss kg, batch | Only approved weight feeds piece earnings |

**Release decision** — Is the full net weight classified? Run [ALG-I08-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I08-2 · Resolve an exception

A repeated scale ticket must not create another harvest lot or wage input.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Crop cycle** with **Weigh ticket** and the existing **Grading** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I08-3 · Correct a completed case

Start from the confirmed **Grading** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **yield per hectare, grading loss** at the same cutoff. Do not resubmit the entire original case.

## UC-I08-4 · Shared harvest ticket

**Trigger and handling.** Two crews contribute to one verified weigh ticket. The field supervisor proposes credited weights and both crew leads confirm the split.

**Required outcome.** Crew shares plus unassigned mass must equal net weight. A crew dispute holds its pay input without duplicating the harvest receipt.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
