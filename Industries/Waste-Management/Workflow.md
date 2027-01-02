# I47 · Collection accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I47-1 · Process a normal case

**Participants.** The route clerk supplies evidence. The facility supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Collection manifest](01-Collection-manifest.md) | Verify contractual collection event | customer, route, material class, collection ID | Do not combine incompatible billing units |
| [Facility ticket](02-Facility-ticket.md) | Link verified facility receipts | load, facility, inbound mass, rejected mass | Exclude duplicate weighbridge tickets |
| [Service reconciliation](03-Service-reconciliation.md) | Match chargeable events to agreed terms | accepted quantity, fee basis, exceptions, invoice | Separate facility charges from customer revenue |

**Release decision** — Is every billed collection evidenced? Run [ALG-I47-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I47-2 · Resolve an exception

Unmatched facilities or missing transfer evidence remain in a review queue for the responsible operator.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Collection manifest** with **Facility ticket** and the existing **Service reconciliation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I47-3 · Correct a completed case

Start from the confirmed **Service reconciliation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unmatched tickets, accepted mass** at the same cutoff. Do not resubmit the entire original case.

## UC-I47-4 · Rejected facility load

**Trigger and handling.** A facility accepts only part of a collection. Match the credited quantity to the facility ticket and retain documented custody for the remainder.

**Required outcome.** A further facility receipt must reference the outstanding portion. Total accepted mass cannot exceed the original verified collection without review.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
