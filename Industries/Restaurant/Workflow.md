# I15 · Kitchen and table service

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I15-1 · Process a normal case

**Participants.** The server supplies evidence. The shift lead decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Table order](01-Table-order.md) | Open a ticket and confirm item modifiers | table, seat, menu revision, modifier | Do not merge different table sessions |
| [Kitchen dispatch](02-Kitchen-dispatch.md) | Route only changed quantities to kitchen | ticket line, station, sent units, voids | Cancel prepared items through recorded waste review |
| [Split check](03-Split-check.md) | Allocate shared items and close each seat | seat, shared item, share, tender | Prevent payment of an already closed share |

**Release decision** — Do seat totals equal the final check? Run [ALG-I15-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I15-2 · Resolve an exception

A printer timeout must not resend a prepared dish as new demand.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Table order** with **Kitchen dispatch** and the existing **Split check** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I15-3 · Correct a completed case

Start from the confirmed **Split check** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unpaid tables, kitchen voids** at the same cutoff. Do not resubmit the entire original case.

## UC-I15-4 · Kitchen cancellation after preparation

**Trigger and handling.** Compare a cancelled dish with the last acknowledged kitchen ticket. Separate unsent, accepted and already prepared quantities.

**Required outcome.** Unsent lines require no kitchen reversal. Prepared portions require a documented waste or alternative disposition before releasing the bill correction.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
