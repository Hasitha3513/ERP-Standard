# I14 · Shipment costing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I14-1 · Process a normal case

**Participants.** The trade officer supplies evidence. The cost controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Shipment file](01-Shipment-file.md) | Match commercial and transport references | entry, shipment, invoice, currency | Retain original currency evidence |
| [Document review](02-Document-review.md) | Resolve count discrepancies | packing count, declared count, clearance evidence | An internal correction is not clearance |
| [Landed allocation](03-Landed-allocation.md) | Distribute approved charges to receipts | receipt, driver weight, freight, allocated cost | Exclude duplicate charges and zero denominators |

**Release decision** — Are clearance and allocation evidence complete? Run [ALG-I14-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I14-2 · Resolve an exception

Late freight requires splitting the adjustment between sold and remaining quantities under reviewed policy.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Shipment file** with **Document review** and the existing **Landed allocation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I14-3 · Correct a completed case

Start from the confirmed **Landed allocation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unallocated charges, clearance delays** at the same cutoff. Do not resubmit the entire original case.

## UC-I14-4 · One shipment in two receipts

**Trigger and handling.** A shipment arrives in two deliveries. Link the customs entry and charge pool to each actual receipt line, retaining provisional allocations.

**Required outcome.** On the second receipt reconcile the difference between provisional and final shares. Never apply the whole freight invoice to both receipts.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
