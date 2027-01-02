# I38 · Ticketed events

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I38-1 · Process a normal case

**Participants.** The box office agent supplies evidence. The event controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Seat plan](01-Seat-plan.md) | Freeze the approved commercial seat plan | venue, zone, event, sellable capacity | Exclude blocked capacity |
| [Ticket hold](02-Ticket-hold.md) | Convert valid holds to issued tickets | seat reference, cart, expiry, payment | Prevent concurrent claims on a seat |
| [Entry reconciliation](03-Entry-reconciliation.md) | Count distinct admitted tickets | ticket, admission time, cancellation, reentry | Do not treat retries as additional attendance |

**Release decision** — Are valid tickets within sellable capacity? Run [ALG-I38-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I38-2 · Resolve an exception

Late payment for a released seat requires a fresh allocation or refund review.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Seat plan** with **Ticket hold** and the existing **Entry reconciliation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I38-3 · Correct a completed case

Start from the confirmed **Entry reconciliation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unused seats, duplicate admissions** at the same cutoff. Do not resubmit the entire original case.

## UC-I38-4 · Admission during network outage

**Trigger and handling.** Two gates record the same ticket while offline. Preserve gate, local time and scan IDs and send the conflicting pair for reconciliation.

**Required outcome.** Attendance counts one ticket unless an approved reentry exists. Flag possible double entry separately and preserve both scans.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
