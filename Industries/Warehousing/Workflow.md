# I55 · Third-party storage

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I55-1 · Process a normal case

**Participants.** The warehouse clerk supplies evidence. The contract manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Client custody](01-Client-custody.md) | Verify client ownership at intake | owner, pallet ID, bin, arrival | Keep same-SKU inventory separated by owner |
| [Occupancy events](02-Occupancy-events.md) | Capture daily occupancy by agreement | pallet, check-in, check-out, movement | Internal moves cannot create extra pallet-days |
| [Storage statement](03-Storage-statement.md) | Reconcile service charges to floor records | client, period, chargeable days, rate | Exclude another client from statements |

**Release decision** — Are all billed pallet-days supported by custody? Run [ALG-I55-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I55-2 · Resolve an exception

An exit recorded after statement close requires evidence and a linked adjustment.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Client custody** with **Occupancy events** and the existing **Storage statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I55-3 · Correct a completed case

Start from the confirmed **Storage statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **pallet-days, occupancy discrepancies** at the same cutoff. Do not resubmit the entire original case.

## UC-I55-4 · Pallet ownership change

**Trigger and handling.** A customer authorizes title transfer to another client while the pallet stays in the same bin. Verify both mandates and effective cutoff.

**Required outcome.** End one chargeable ownership interval before starting the next. Total client pallet-days must not exceed physical occupancy under the selected policy.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
