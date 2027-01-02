# I54 · Bulk order pricing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I54-1 · Process a normal case

**Participants.** The account executive supplies evidence. The credit manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Trade terms](01-Trade-terms.md) | Select active wholesale terms | customer group, pack factor, quantity break, expiry | Do not mix cartons and units |
| [Credit reservation](02-Credit-reservation.md) | Reserve exposure for confirmed orders | open debt, active holds, proposed value, ceiling | Avoid concurrent use of remaining credit |
| [Bulk fulfilment](03-Bulk-fulfilment.md) | Invoice accepted quantities at agreed rates | ordered units, accepted units, backorder, billable | Do not reprice the remaining quantity without agreement |

**Release decision** — Does exposure remain within the customer limit? Run [ALG-I54-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I54-2 · Resolve an exception

Partial delivery consumes existing exposure instead of reserving the full order again.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Trade terms** with **Credit reservation** and the existing **Bulk fulfilment** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I54-3 · Correct a completed case

Start from the confirmed **Bulk fulfilment** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **credit holds, open carton equivalents** at the same cutoff. Do not resubmit the entire original case.

## UC-I54-4 · Pack-size revision

**Trigger and handling.** The supplier changes a carton from twelve units to ten after order confirmation. Preserve the accepted base quantity and price basis.

**Required outcome.** Use the approved replacement pack factor for subsequent supply only. Repack or request a buyer-approved revision to cover shortages.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
