# I45 · Landing and auction

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I45-1 · Process a normal case

**Participants.** The landing clerk supplies evidence. The auction supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Landing receipt](01-Landing-receipt.md) | Record verified landing weight | vessel reference, lot, net kg, owner | Preserve separate owner lots |
| [Auction lots](02-Auction-lots.md) | Allocate accepted bids to distinct quantities | grade, offer weight, buyer, accepted rate | Do not sell more than the eligible weight |
| [Seller settlement](03-Seller-settlement.md) | Reconcile auction proceeds to remaining stock | sold kg, proceeds, agreed fee, seller due | Document fee agreement before deduction |

**Release decision** — Do auction allocations fit the landing? Run [ALG-I45-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I45-2 · Resolve an exception

If a buyer withdraws before confirmation, release the allocation without creating a receipt.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Landing receipt** with **Auction lots** and the existing **Seller settlement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I45-3 · Correct a completed case

Start from the confirmed **Seller settlement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unsold kg, unsettled proceeds** at the same cutoff. Do not resubmit the entire original case.

## UC-I45-4 · Shared landing costs

**Trigger and handling.** Multiple owners share one auction landing. Confirm the documented fee basis before allocating the common charge among sellers.

**Required outcome.** Reconcile all owner charges to one source fee. Do not allocate fees to unsold lots unless the reviewed agreement requires it.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
