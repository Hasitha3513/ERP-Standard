# I40 · Franchise settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I40-1 · Process a normal case

**Participants.** The outlet accountant supplies evidence. The franchise controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Agreement terms](01-Agreement-terms.md) | Confirm agreement effective at sale time | outlet, brand, territory, rate version | Do not share unrestricted outlet data |
| [Sales declaration](02-Sales-declaration.md) | Match summarized outlet totals | outlet period, accepted sales, exclusions, returns | Remove duplicate reporting batches |
| [Royalty statement](03-Royalty-statement.md) | Calculate agreed royalty and issue statement | eligible base, rate, credit, settlement | Keep brand contributions separately documented |

**Release decision** — Is the declared base reconciled to agreed sales? Run [ALG-I40-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I40-2 · Resolve an exception

A late outlet return adjusts the original reporting period through a linked credit.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Agreement terms** with **Sales declaration** and the existing **Royalty statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I40-3 · Correct a completed case

Start from the confirmed **Royalty statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **royalty variance, undeclared outlets** at the same cutoff. Do not resubmit the entire original case.

## UC-I40-4 · Territory transfer

**Trigger and handling.** An outlet changes franchise owner during a royalty period. Separate sales by the effective handover date and route later returns to the original source.

**Required outcome.** Report each operator's applicable base separately and prevent the same outlet-day entering both declarations.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
