# I03 · Consignment freight

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I03-1 · Process a normal case

**Participants.** The dispatcher supplies evidence. The transport manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Waybill](01-Waybill.md) | Validate consignment and promised window | shipper, destination, packages, weight | Retain individual waybills on shared trips |
| [Load consolidation](02-Load-consolidation.md) | Calculate load after every stop | trip, leg, pickup, delivery | Check volume and mass independently |
| [Carrier settlement](03-Carrier-settlement.md) | Allocate shared carrier charges | proof, charge basis, fee, invoice | Reject duplicate freight bills |

**Release decision** — Does every leg fit the booked vehicle? Run [ALG-I03-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I03-2 · Resolve an exception

Split the pickup and preserve the unassigned balance on its original waybill.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Waybill** with **Load consolidation** and the existing **Carrier settlement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I03-3 · Correct a completed case

Start from the confirmed **Carrier settlement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **peak utilization, undelivered packages** at the same cutoff. Do not resubmit the entire original case.

## UC-I03-4 · Waiting-time dispute

**Trigger and handling.** A vehicle arrives at 09:30 for a 10:00 slot and leaves at 11:15. Retain both arrival and appointment evidence and apply the contract start rule.

**Required outcome.** Counting from arrival gives 105 minutes and counting from the slot gives 75. Obtain the agreed basis before applying a free-time allowance.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
