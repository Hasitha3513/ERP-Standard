# I53 · Vehicle economics

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I53-1 · Process a normal case

**Participants.** The fleet officer supplies evidence. The transport controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Vehicle availability](01-Vehicle-availability.md) | Confirm eligible planned usage | registration, driver, assignment, service block | An unresolved blocking repair prevents dispatch |
| [Trip log](02-Trip-log.md) | Validate consecutive meter readings | odometer start, end, fuel, route | Isolate meter replacements and missing distances |
| [Cost comparison](03-Cost-comparison.md) | Compute weighted operating cost | eligible expense, distance, period, vehicle class | Exclude missing distance and disclose omitted trips |

**Release decision** — Is eligible distance positive and complete? Run [ALG-I53-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I53-2 · Resolve an exception

A zero-distance repair cost must remain visible in the full cost report even when excluded from trip rates.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Vehicle availability** with **Trip log** and the existing **Cost comparison** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I53-3 · Correct a completed case

Start from the confirmed **Cost comparison** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **cost per kilometre, excluded distance** at the same cutoff. Do not resubmit the entire original case.

## UC-I53-4 · Replacement vehicle

**Trigger and handling.** A driver transfers a route to another vehicle after a breakdown. End the first vehicle log and open the second with its own meter reading.

**Required outcome.** Sum the two valid distances. Do not subtract an odometer from a different vehicle or duplicate the route delivery.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
