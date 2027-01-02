# I39 · Matter administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I39-1 · Process a normal case

**Participants.** The matter coordinator supplies evidence. The responsible partner decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Matter acceptance](01-Matter-acceptance.md) | Record an authorized conflict review | client token, matter, conflict decision, access group | Do not expose unrelated matter details |
| [Time recording](02-Time-recording.md) | Approve billable effort under engagement terms | matter, professional, duration, charge category | Restrict privileged descriptions |
| [Fee review](03-Fee-review.md) | Prepare reviewed client statement | approved units, agreed rate, expenses, reductions | Separate third-party funds from operating fees |

**Release decision** — Are matter access and charges approved? Run [ALG-I39-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I39-2 · Resolve an exception

A newly identified conflict restricts access pending authorized review. No automated legal conclusion is made.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Matter acceptance** with **Time recording** and the existing **Fee review** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I39-3 · Correct a completed case

Start from the confirmed **Fee review** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unbilled work, pending reviews** at the same cutoff. Do not resubmit the entire original case.

## UC-I39-4 · Matter reassignment

**Trigger and handling.** A partner moves a matter to another team after billing review. Recheck matter-specific permissions, restricted documents and pending exports.

**Required outcome.** Prior approved fees remain traceable. A transferred user cannot retrieve privileged notes unless the new access review permits it.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
