# I18 · Property transactions

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I18-1 · Process a normal case

**Participants.** The property officer supplies evidence. The portfolio manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Unit availability](01-Unit-availability.md) | Identify units for sale or occupancy | project, unit, tenure, blocked dates | Reject overlapping exclusive commitments |
| [Reservation terms](02-Reservation-terms.md) | Reserve a unit against agreed evidence | buyer, booking expiry, deposit, version | Do not recognize a deposit as final handover |
| [Instalment ledger](03-Instalment-ledger.md) | Match approved stages and collections | milestone, due amount, receipt, released unit | Prevent duplicate milestone demands |

**Release decision** — Are due milestones and receipts matched? Run [ALG-I18-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I18-2 · Resolve an exception

An expired booking with disputed deposit requires review before reallocation.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Unit availability** with **Reservation terms** and the existing **Instalment ledger** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I18-3 · Correct a completed case

Start from the confirmed **Instalment ledger** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **vacant units, overdue instalments** at the same cutoff. Do not resubmit the entire original case.

## UC-I18-4 · Option expiry and rebooking

**Trigger and handling.** A booking expires while a bank reference is pending. Temporarily mark the unit for review before promising it to a second buyer.

**Required outcome.** If money arrives late, verify the unit is still available. Never restore the earlier exclusive claim over an accepted later booking.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
