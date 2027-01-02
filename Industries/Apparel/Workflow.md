# I04 · Style production

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I04-1 · Process a normal case

**Participants.** The merchandiser supplies evidence. The production manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Buyer matrix](01-Buyer-matrix.md) | Freeze the accepted size breakdown | style, colour, size, ordered units | Do not pool different buyer revisions |
| [Cut bundles](02-Cut-bundles.md) | Trace fabric into sewing bundles | roll, shade, cut count, bundle | Keep incompatible shades separate |
| [Ratio packing](03-Ratio-packing.md) | Build buyer-specific assortment | carton, size, passed units, label | Only inspected units qualify |

**Release decision** — Can each carton meet the exact ratio? Run [ALG-I04-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I04-2 · Resolve an exception

A carton of eight with the wrong size mix must be reopened and rescanned.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Buyer matrix** with **Cut bundles** and the existing **Ratio packing** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I04-3 · Correct a completed case

Start from the confirmed **Ratio packing** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **ratio compliance, fabric yield** at the same cutoff. Do not resubmit the entire original case.

## UC-I04-4 · Buyer size amendment

**Trigger and handling.** After cutting begins the buyer replaces the size curve. Partition bundles into already sewn, cut but unused and uncut work. Obtain buyer disposition per group.

**Required outcome.** Keep old labels on accepted prior work. Record authorized relabelling or rework against the new revision without consuming the same fabric twice.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
