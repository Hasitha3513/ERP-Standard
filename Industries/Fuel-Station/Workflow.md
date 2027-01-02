# I59 · Forecourt settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I59-1 · Process a normal case

**Participants.** The shift cashier supplies evidence. The station manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Shift register](01-Shift-register.md) | Capture authorized commercial meter totals | outlet, dispenser reference, opening, closing | Handle resets separately |
| [Sales allocation](02-Sales-allocation.md) | Compare meter change to recorded sales | product, metered units, approved non-sale, receipt units | Separate non-sale movements from customer receipts |
| [Tender handover](03-Tender-handover.md) | Reconcile shift takings by method | cash, card, fleet account, verified drop | Account sales must not increase cash due |

**Release decision** — Do meter-based sales and receipts agree? Run [ALG-I59-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I59-2 · Resolve an exception

Missing commercial readings keep the comparison provisional and require authorized review.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Shift register** with **Sales allocation** and the existing **Tender handover** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I59-3 · Correct a completed case

Start from the confirmed **Tender handover** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **volume discrepancy, drawer variance** at the same cutoff. Do not resubmit the entire original case.

## UC-I59-4 · Shift boundary

**Trigger and handling.** A sale starts before drawer close but payment is confirmed later. Retain the meter interval, transaction reference and both shift identifiers.

**Required outcome.** Apply the documented cutoff once. Show any timing difference separately until the next shift reconciliation confirms it.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
