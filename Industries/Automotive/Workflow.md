# I12 · Workshop service

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I12-1 · Process a normal case

**Participants.** The service adviser supplies evidence. The workshop manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Vehicle intake](01-Vehicle-intake.md) | Capture condition and approved estimate | vehicle, odometer, customer concern, estimate | Require new consent for extra work |
| [Job card](02-Job-card.md) | Track actual work and parts use | technician, labour hours, issued parts, returned parts | Do not bill unused stock |
| [Warranty split](03-Warranty-split.md) | Separate covered and chargeable items | covered lines, customer lines, claim, handover | Do not collect the same line twice |

**Release decision** — Does installed quantity match approved work? Run [ALG-I12-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I12-2 · Resolve an exception

A failed repair visit stays linked to the original warranty claim.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Vehicle intake** with **Job card** and the existing **Warranty split** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I12-3 · Correct a completed case

Start from the confirmed **Warranty split** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **first visit completion, parts variance** at the same cutoff. Do not resubmit the entire original case.

## UC-I12-4 · Extra repair discovery

**Trigger and handling.** A technician proposes another component after teardown. Hold the new operation, send a revised estimate and keep the approved original work selectable.

**Required outcome.** A declined line cannot become billable. Return unused stock through a linked issue reversal and retain the technician finding.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
