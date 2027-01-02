# I52 · Building services

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I52-1 · Process a normal case

**Participants.** The facilities coordinator supplies evidence. The property manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Space register](01-Space-register.md) | Identify chargeable occupied spaces | building, floor, area, occupation dates | Do not include excluded common space twice |
| [Maintenance requests](02-Maintenance-requests.md) | Separate recoverable work from landlord responsibility | asset, tenant reference, fault, completion | Keep disputed repairs outside common costs |
| [Service allocation](03-Service-allocation.md) | Apportion common costs under approved terms | period, eligible cost, area days, charge | Retain unrecoverable residuals separately |

**Release decision** — Are occupied area and recoverable costs evidenced? Run [ALG-I52-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I52-2 · Resolve an exception

An empty eligible population blocks allocation and requires owner review.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Space register** with **Maintenance requests** and the existing **Service allocation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I52-3 · Correct a completed case

Start from the confirmed **Service allocation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **cost per area-day, open repairs** at the same cutoff. Do not resubmit the entire original case.

## UC-I52-4 · Mid-month occupant change

**Trigger and handling.** A suite changes tenant midway through the period. Record the exact handover boundary and any unoccupied days separately.

**Required outcome.** The outgoing and incoming area-days must not overlap. Preserve unallocated vacancy costs under the approved ownership policy.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
