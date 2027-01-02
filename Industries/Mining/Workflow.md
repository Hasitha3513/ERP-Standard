# I30 · Quarry dispatch

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I30-1 · Process a normal case

**Participants.** The weighbridge clerk supplies evidence. The dispatch manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Haul register](01-Haul-register.md) | Identify the approved commercial load | vehicle, source zone, material grade, ticket | Do not combine different material grades |
| [Weighbridge pair](02-Weighbridge-pair.md) | Pair verified weighings for one vehicle | ticket, loaded mass, tare, unit | Reject stale or incompatible tare evidence |
| [Stockpile issue](03-Stockpile-issue.md) | Reconcile dispatched weight to stock movement | stockpile, net tonnes, consignee, delivery | Require documented differences between scales |

**Release decision** — Is the paired weight valid and available? Run [ALG-I30-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I30-2 · Resolve an exception

A reused ticket cannot trigger another stock issue or invoice.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Haul register** with **Weighbridge pair** and the existing **Stockpile issue** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I30-3 · Correct a completed case

Start from the confirmed **Stockpile issue** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **tonnes dispatched, scale discrepancies** at the same cutoff. Do not resubmit the entire original case.

## UC-I30-4 · Split truckload delivery

**Trigger and handling.** The receiver accepts part of a load and documents the rejected weight. Link both outcomes to the original paired weigh ticket.

**Required outcome.** Accepted, rejected and disputed tonnes must equal dispatched tonnes. Confirm returned material separately before increasing available stock.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
