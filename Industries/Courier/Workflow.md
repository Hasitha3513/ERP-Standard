# I56 · Parcel delivery

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I56-1 · Process a normal case

**Participants.** The depot coordinator supplies evidence. The delivery supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Parcel acceptance](01-Parcel-acceptance.md) | Issue unique parcel reference | tracking ID, origin, service class, COD due | Prevent duplicate intake scans |
| [Attempt history](02-Attempt-history.md) | Record every delivery attempt | parcel, attempt, delivery outcome, recipient proof | Do not mark failed attempts as delivered |
| [COD remittance](03-COD-remittance.md) | Match collection and seller remittance | parcel, collected, remitted, beneficiary | Exclude uncollected returns from seller payout |

**Release decision** — Does each remitted parcel have confirmed collection? Run [ALG-I56-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I56-2 · Resolve an exception

An offline confirmation arriving after a return scan requires investigation before remittance.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Parcel acceptance** with **Attempt history** and the existing **COD remittance** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I56-3 · Correct a completed case

Start from the confirmed **COD remittance** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **first-attempt success, pending remittances** at the same cutoff. Do not resubmit the entire original case.

## UC-I56-4 · Return to sender

**Trigger and handling.** Multiple attempts fail and a parcel is returned to the sender. Obtain signed return evidence and resolve any recorded collection attempt.

**Required outcome.** No seller payout is due on uncollected COD. Keep any approved return-service fee on a separate service line.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
