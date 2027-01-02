# I05 · Batch traceability

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I05-1 · Process a normal case

**Participants.** The batch recorder supplies evidence. The quality lead decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Material intake](01-Material-intake.md) | Record verified incoming lots | lot, supplier, expiry, disposition | Blocked receipts cannot enter available stock |
| [Batch genealogy](02-Batch-genealogy.md) | Connect all consumed lots to outputs | input lot, output lot, quantity, rework | Preserve rework links between batches |
| [Recall accounting](03-Recall-accounting.md) | Account for affected shipments | affected units, consignee, recovered, held | Do not double count recovered goods |

**Release decision** — Are all affected units traceable? Run [ALG-I05-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I05-2 · Resolve an exception

Missing supplier lot evidence keeps affected stock on hold for the quality owner.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Material intake** with **Batch genealogy** and the existing **Recall accounting** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I05-3 · Correct a completed case

Start from the confirmed **Recall accounting** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **trace coverage, outstanding recall units** at the same cutoff. Do not resubmit the entire original case.

## UC-I05-4 · Split and recombined lots

**Trigger and handling.** One component lot enters batches A and B. Both contribute to rework C. Traverse both paths and retain references to the original holds.

**Required outcome.** Count final C once. Report any remaining A and B separately and verify that no intermediate quantity also appears as finished stock.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
