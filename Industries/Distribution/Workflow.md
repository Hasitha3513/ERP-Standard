# I02 · Van sales

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I02-1 · Process a normal case

**Participants.** The route seller supplies evidence. The depot supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Route allocation](01-Route-allocation.md) | Move verified load into van custody | van, SKU, load, route | Exclude goods allocated to another van |
| [Shop visit](02-Shop-visit.md) | Record delivered quantities and collections | stop, signed units, receipt, credit | Separate credit sales from collected cash |
| [Depot return](03-Depot-return.md) | Count residual goods and hand over funds | unsold, damaged, carried, cash handed | Do not treat damaged goods as sales |

**Release decision** — Do van stock and cash both reconcile? Run [ALG-I02-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I02-2 · Resolve an exception

Missing stock must be investigated even when cash balances.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Route allocation** with **Shop visit** and the existing **Depot return** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I02-3 · Correct a completed case

Start from the confirmed **Depot return** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **van variance, collection gap** at the same cutoff. Do not resubmit the entire original case.

## UC-I02-4 · Overnight van load

**Trigger and handling.** A seller ends the route without returning to the depot. Seal the recorded remaining load, transfer driver custody and confirm the next opening count.

**Required outcome.** The next opening must equal the signed carryover. A mismatch remains a van variance and cannot become a new supplier receipt.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
