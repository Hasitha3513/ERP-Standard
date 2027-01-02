# I50 · Plant hire

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I50-1 · Process a normal case

**Participants.** The rental agent supplies evidence. The fleet supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Hire window](01-Hire-window.md) | Reserve an eligible serial | asset, checkout, expected return, buffer | Include inspection time in capacity |
| [Meter handover](02-Meter-handover.md) | Confirm actual usage and condition | dispatch, initial reading, final reading, included hours | Flag meter resets for verification |
| [Deposit settlement](03-Deposit-settlement.md) | Offset only authorized charges | deposit, usage fee, approved damage, refund | Do not release a failed asset from maintenance |

**Release decision** — Are meter evidence and charge approvals complete? Run [ALG-I50-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I50-2 · Resolve an exception

A disputed damage amount remains outside final confirmed charges until independently reviewed.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Hire window** with **Meter handover** and the existing **Deposit settlement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I50-3 · Correct a completed case

Start from the confirmed **Deposit settlement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **fleet utilization, deposits pending** at the same cutoff. Do not resubmit the entire original case.

## UC-I50-4 · Early return and extension conflict

**Trigger and handling.** A customer requests two extra days while another party holds the next slot. Include inspection buffer before testing overlap.

**Required outcome.** Retain the existing confirmed reservation until a lawful alternative is accepted. A denied extension must not create automatic extra rental revenue.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
