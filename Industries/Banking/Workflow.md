# I19 · Branch settlement administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I19-1 · Process a normal case

**Participants.** The branch reconciler supplies evidence. The independent controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Batch intake](01-Batch-intake.md) | Import authorized core-system summaries | branch, external batch, value date, currency | Exclude customer credentials and raw account details |
| [Clearing comparison](02-Clearing-comparison.md) | Match distinct clearing references | reference, signed amount, settlement date, status | Do not net different currencies or dates |
| [Suspense resolution](03-Suspense-resolution.md) | Route unmatched items to independent review | difference, owner, evidence, disposition | Do not create balancing entries automatically |

**Release decision** — Do core and settlement totals agree by batch? Run [ALG-I19-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I19-2 · Resolve an exception

A duplicate settlement reference must not be counted twice or clear another branch. Core banking decisions remain external.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Batch intake** with **Clearing comparison** and the existing **Suspense resolution** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I19-3 · Correct a completed case

Start from the confirmed **Suspense resolution** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **suspense ageing, unmatched batches** at the same cutoff. Do not resubmit the entire original case.

## UC-I19-4 · Unmatched reversal

**Trigger and handling.** An external reversal arrives before its original settlement batch. Hold the reference and request the missing original from the authorized record owner.

**Required outcome.** After matching, show the original and reversal separately at their value dates. Netting across unrelated customers or currencies is prohibited.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
