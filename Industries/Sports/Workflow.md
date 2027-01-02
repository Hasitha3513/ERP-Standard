# I48 · Membership and facilities

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I48-1 · Process a normal case

**Participants.** The club coordinator supplies evidence. The club manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Membership plan](01-Membership-plan.md) | Verify active access on booking date | member, active dates, entitlement, freeze | Respect membership suspensions |
| [Court scheduling](02-Court-scheduling.md) | Reserve available facility intervals | court, start, duration, booking | Reject conflicting exclusive bookings |
| [Attendance credit](03-Attendance-credit.md) | Apply confirmed visits to member allowance | session, visit reference, included visits, balance | Do not charge a cancelled eligible visit |

**Release decision** — Are interval and membership entitlement valid? Run [ALG-I48-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I48-2 · Resolve an exception

A facility closure releases the reservation and restores any unused credit exactly once.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Membership plan** with **Court scheduling** and the existing **Attendance credit** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I48-3 · Correct a completed case

Start from the confirmed **Attendance credit** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **court utilization, remaining visits** at the same cutoff. Do not resubmit the entire original case.

## UC-I48-4 · Membership freeze

**Trigger and handling.** A member freezes access after a future session is already reserved. Check freeze dates and entitlement rules before keeping or releasing the slot.

**Required outcome.** Restore eligible credits only once. Retain the original cancellation reason and distinguish it from a member no-show.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
