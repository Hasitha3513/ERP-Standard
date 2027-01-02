# I60 · Client service delivery

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I60-1 · Process a normal case

**Participants.** The team leader supplies evidence. The account manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Client queues](01-Client-queues.md) | Define eligible work and response window | client, queue, work type, service target | Keep customer queues and identities isolated |
| [Effort review](02-Effort-review.md) | Validate accepted effort against timesheets | case, approved minutes, nonbillable time, disposition | Do not charge internal training to the client |
| [Service statement](03-Service-statement.md) | Calculate service attainment and fee evidence | accepted cases, timely cases, excluded cases, charges | Apply only approved service credits |

**Release decision** — Is the eligible case cohort reconciled? Run [ALG-I60-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I60-2 · Resolve an exception

A reopened case follows the agreed counting policy and cannot earn two fees for the same resolution.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Client queues** with **Effort review** and the existing **Service statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I60-3 · Correct a completed case

Start from the confirmed **Service statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **service attainment, unbilled minutes** at the same cutoff. Do not resubmit the entire original case.

## UC-I60-4 · Client queue transfer

**Trigger and handling.** An unresolved case is reassigned between delivery teams. Preserve original client ownership, first receipt time and permitted pause intervals.

**Required outcome.** Report a single customer case. Prevent duplicate handling fees and avoid resetting the response clock merely because a team changed.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
