# I22 · Lease servicing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I22-1 · Process a normal case

**Participants.** The lease officer supplies evidence. The finance reviewer decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Asset schedule](01-Asset-schedule.md) | Link one approved funded asset to the schedule | asset tag, agreement, dated instalment, party | Verify ownership and custody independently |
| [Payment application](02-Payment-application.md) | Apply receipts in the contract-approved order | due line, amount, receipt, residual | Do not invent an allocation priority |
| [End of term](03-End-of-term.md) | Track authorized return or ownership transfer | inspection, residual decision, closure evidence, handover | Payment alone cannot transfer title |

**Release decision** — Are all scheduled obligations and custody decisions resolved? Run [ALG-I22-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I22-2 · Resolve an exception

An early settlement request needs a reviewed quotation and a separate closure decision.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Asset schedule** with **Payment application** and the existing **End of term** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I22-3 · Correct a completed case

Start from the confirmed **End of term** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **open contracts, term-end exceptions** at the same cutoff. Do not resubmit the entire original case.

## UC-I22-4 · Asset return before maturity

**Trigger and handling.** Record actual return and inspection against the funded asset. Request an independently approved settlement decision for remaining obligations.

**Required outcome.** Keep returned custody separate from contract closure. Prevent transfer or resale while ownership release remains unresolved.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
