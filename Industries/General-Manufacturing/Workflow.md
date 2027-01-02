# I13 · Discrete production

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I13-1 · Process a normal case

**Participants.** The production planner supplies evidence. The plant manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Production baseline](01-Production-baseline.md) | Select the effective recipe and route | item, revision, target, routing | Preserve released revisions |
| [Material netting](02-Material-netting.md) | Aggregate shared component demand | component, demand, free stock, inbound | Do not deduct the same stock twice |
| [Job close](03-Job-close.md) | Reconcile work in progress | actual issues, output, conversion cost, scrap | Block closure with unexplained consumption |

**Release decision** — Can all material and output quantities reconcile? Run [ALG-I13-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I13-2 · Resolve an exception

Zero accepted output keeps the job in exception review for cost disposition.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Production baseline** with **Material netting** and the existing **Job close** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I13-3 · Correct a completed case

Start from the confirmed **Job close** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unit cost, production variance** at the same cutoff. Do not resubmit the entire original case.

## UC-I13-4 · Shared component demand

**Trigger and handling.** Two released products consume the same component with requirements of twelve and eight. Combine these before deducting the common free balance.

**Required outcome.** With fifteen free, shortage is five overall. Document which job receives the scarce units and how the other promise changes.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
