# I31 · Bulk fuel custody

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I31-1 · Process a normal case

**Participants.** The terminal clerk supplies evidence. The inventory controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Storage register](01-Storage-register.md) | Identify authorized custody balances | tank reference, product, owner, agreed unit | Keep third-party holdings separate |
| [Movement documents](02-Movement-documents.md) | Record externally verified commercial movements | transfer reference, accepted receipt, issue, cutoff | Require matching measurement basis |
| [Period balance](03-Period-balance.md) | Compare recorded and independently measured balances | opening, movements, closing, approved adjustments | Do not infer technical causes from a variance |

**Release decision** — Are all quantities comparable and supported? Run [ALG-I31-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I31-2 · Resolve an exception

Quarantine incompatible measurements for specialist review. This model covers commercial records only.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Storage register** with **Movement documents** and the existing **Period balance** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I31-3 · Correct a completed case

Start from the confirmed **Period balance** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **custody variance, unmatched transfers** at the same cutoff. Do not resubmit the entire original case.

## UC-I31-4 · Transfer in transit

**Trigger and handling.** Dispatch and receipt occur in different reporting windows. Record the same transfer ID and the authorized measurement basis on both sides.

**Required outcome.** Keep the outstanding quantity in transit until matched. A pending transfer is neither a confirmed loss nor a second receipt.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
