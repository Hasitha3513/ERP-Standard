# I33 · Print production

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I33-1 · Process a normal case

**Participants.** The estimator supplies evidence. The production lead decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Artwork control](01-Artwork-control.md) | Approve exact artwork before scheduling | job, proof version, trim size, client signoff | Withdraw superseded proofs |
| [Sheet planning](02-Sheet-planning.md) | Estimate whole sheets needed | finished units, impressions per sheet, setup sheets, stock | Use the approved layout only |
| [Finishing count](03-Finishing-count.md) | Match accepted output to order tolerance | passed units, rejects, overrun, delivery | Do not bill waste or unapproved excess |

**Release decision** — Are layout and output within approved limits? Run [ALG-I33-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I33-2 · Resolve an exception

A proof revision after release blocks unfinished work until the owner decides on reprinting.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Artwork control** with **Sheet planning** and the existing **Finishing count** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I33-3 · Correct a completed case

Start from the confirmed **Finishing count** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **sheets per good unit, reprint losses** at the same cutoff. Do not resubmit the entire original case.

## UC-I33-4 · Partial reprint

**Trigger and handling.** A client rejects a subset of delivered labels. Count accepted and rejected pieces against the approved artwork revision before scheduling a remake.

**Required outcome.** Link the remake to the complaint. Replace only eligible rejected units and keep a no-charge replacement separate from an additional paid order.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
