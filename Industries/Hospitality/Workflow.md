# I07 · Hotel stay

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I07-1 · Process a normal case

**Participants.** The front desk agent supplies evidence. The night auditor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Room inventory](01-Room-inventory.md) | Reserve eligible room nights | room, arrival, departure, block | Exclude out-of-service rooms |
| [Guest folio](02-Guest-folio.md) | Route accepted outlet charges to the folio | stay, night, room charge, outlet reference | Never collect a transferred charge twice |
| [Night audit](03-Night-audit.md) | Balance folio and notify housekeeping | business date, deposit, settlement, room status | Keep unsettled late charges visible |

**Release decision** — Are all room nights and outlet charges accounted for? Run [ALG-I07-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I07-2 · Resolve an exception

A checkout-day extension requires a new availability check before extending the stay.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Room inventory** with **Guest folio** and the existing **Night audit** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I07-3 · Correct a completed case

Start from the confirmed **Night audit** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **occupied room nights, open folios** at the same cutoff. Do not resubmit the entire original case.

## UC-I07-4 · Room move after night audit

**Trigger and handling.** A guest moves rooms mid-stay. Close the old allocation at the move boundary and transfer the remaining nights and open folio reference.

**Required outcome.** Honor the closed night in the original room. Block overlapping occupied nights unless an approved dual-room charge exists. Create cleaning tasks for the released room.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
