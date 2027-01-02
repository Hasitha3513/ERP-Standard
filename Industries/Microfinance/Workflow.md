# I21 · Field collections

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I21-1 · Process a normal case

**Participants.** The collection officer supplies evidence. The branch supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Repayment schedule](01-Repayment-schedule.md) | Load a reviewed payment schedule | agreement, instalment, due date, approved amount | No automated credit eligibility decisions |
| [Field receipt](02-Field-receipt.md) | Record customer acknowledgement | device ID, instalment, amount, receipt time | Retain stable receipt references while offline |
| [Cash handover](03-Cash-handover.md) | Match receipt totals to cash handed over | collector, verified deposit, reversal, difference | Do not hide shortages in customer balances |

**Release decision** — Do field receipts match verified handover? Run [ALG-I21-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I21-2 · Resolve an exception

A delayed sync cannot charge a borrower again or erase a prior receipt.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Repayment schedule** with **Field receipt** and the existing **Cash handover** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I21-3 · Correct a completed case

Start from the confirmed **Cash handover** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unsettled field cash, overdue schedule items** at the same cutoff. Do not resubmit the entire original case.

## UC-I21-4 · Collector handover interruption

**Trigger and handling.** A collection route changes hands before devices reconnect. Prepare a signed transfer listing unresolved receipts and physical cash held by each collector.

**Required outcome.** Device synchronization changes evidence completeness. It does not create another customer payment or transfer custody without confirmation.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
