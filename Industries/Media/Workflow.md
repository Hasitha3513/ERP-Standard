# I57 · Advertising inventory

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I57-1 · Process a normal case

**Participants.** The campaign coordinator supplies evidence. The commercial manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Placement contract](01-Placement-contract.md) | Freeze agreed placement terms | campaign, channel, booked units, period | Prevent overlapping exclusive slots |
| [Delivery evidence](02-Delivery-evidence.md) | Match independently confirmed delivery | placement, verified units, invalid units, cutoff | Remove repeated or rejected events |
| [Makegood review](03-Makegood-review.md) | Assign approved replacement inventory | contracted units, eligible delivery, replacement, credit | Do not compensate the same shortfall twice |

**Release decision** — Has eligible delivery met the contracted amount? Run [ALG-I57-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I57-2 · Resolve an exception

An approved monetary credit closes only its specified shortfall and precludes an overlapping replacement.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Placement contract** with **Delivery evidence** and the existing **Makegood review** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I57-3 · Correct a completed case

Start from the confirmed **Makegood review** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **fulfilment rate, open replacements** at the same cutoff. Do not resubmit the entire original case.

## UC-I57-4 · Replacement campaign overlap

**Trigger and handling.** A replacement placement also appears in the normal campaign feed. Compare placement identifiers and the approved shortfall reference.

**Required outcome.** Each verified placement counts toward one obligation only. Stop further replacements once the original shortage has been resolved.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
