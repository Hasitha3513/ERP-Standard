# I16 · Dispensing administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I16-1 · Process a normal case

**Participants.** The dispensing clerk supplies evidence. The authorized pharmacist decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Prescription intake](01-Prescription-intake.md) | Record the external authorization reference | restricted reference, issuer, review state, expiry | Only an authorized professional can clear a hold |
| [Batch issue](02-Batch-issue.md) | Allocate only authorized quantities from eligible lots | product, lot, released units, request reference | Exclude expired and recalled stock |
| [Partial fulfilment](03-Partial-fulfilment.md) | Record actual issue and remaining permission | authorization, issued units, remaining, receipt | No automated substitutions or dosage decisions |

**Release decision** — Is the issue within the verified authorization? Run [ALG-I16-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I16-2 · Resolve an exception

Return disputed goods to quarantine and preserve the original authorization history.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Prescription intake** with **Batch issue** and the existing **Partial fulfilment** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I16-3 · Correct a completed case

Start from the confirmed **Partial fulfilment** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **held requests, near-expiry stock** at the same cutoff. Do not resubmit the entire original case.

## UC-I16-4 · Multiple collection visits

**Trigger and handling.** A verified issue is collected over two visits. Look up the same external authorization and prior issue record before accepting another collection.

**Required outcome.** A renewed external authorization must have its own reference. Neither the old unused balance nor a returned pack automatically grants new issue authority.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
