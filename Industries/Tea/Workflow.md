# I42 · Estate leaf accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I42-1 · Process a normal case

**Participants.** The leaf receiving clerk supplies evidence. The factory manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Leaf intake](01-Leaf-intake.md) | Weigh verified grower deliveries | estate, grower, ticket, net kg | Deduct container weight once |
| [Factory pooling](02-Factory-pooling.md) | Link input lots to output batches | delivery lot, batch, accepted kg, quality status | Keep rejected inputs outside eligible weights |
| [Grower statement](03-Grower-statement.md) | Reconcile accepted quantities to grower payments | accepted kg, approved rate, advances, due | Apply each advance once |

**Release decision** — Do accepted weights reconcile with grower statements? Run [ALG-I42-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I42-2 · Resolve an exception

A disputed ticket is isolated from settlement and retains original weighing evidence.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Leaf intake** with **Factory pooling** and the existing **Grower statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I42-3 · Correct a completed case

Start from the confirmed **Grower statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **accepted kg by grower, unpaid balances** at the same cutoff. Do not resubmit the entire original case.

## UC-I42-4 · Mixed-grower intake

**Trigger and handling.** A transport lot contains several grower tickets. Reconcile individual net weights against the pooled receipt before calculating earnings.

**Required outcome.** Allocate only verified grower shares. Keep a transport variance in review rather than spreading it across supplier payments.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
