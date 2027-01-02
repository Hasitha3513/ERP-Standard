# I37 · Tour packages

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I37-1 · Process a normal case

**Participants.** The travel consultant supplies evidence. The tour manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Itinerary](01-Itinerary.md) | Build the dated package | departure, party size, service dates, currency | Separate provisional and confirmed inventory |
| [Supplier allotment](02-Supplier-allotment.md) | Check every component before confirmation | hotel rooms, transport seats, release date, reference | Release provisional holds on failure |
| [Departure costing](03-Departure-costing.md) | Calculate final package contribution | vendor charges, confirmed guests, shared cost, credits | Use confirmed travellers and comparable currency |

**Release decision** — Can all travellers be accommodated? Run [ALG-I37-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I37-2 · Resolve an exception

A hotel withdrawal requires a replacement or approved customer resolution before departure.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Itinerary** with **Supplier allotment** and the existing **Departure costing** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I37-3 · Correct a completed case

Start from the confirmed **Departure costing** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **available package places, contribution per guest** at the same cutoff. Do not resubmit the entire original case.

## UC-I37-4 · Group cancellation

**Trigger and handling.** Two guests leave a confirmed tour. Check which hotel rooms and transport seats can actually be released under supplier terms.

**Required outcome.** Recalculate shared costs only over remaining confirmed guests for the outlook. Do not retroactively change an accepted customer price without authority.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
