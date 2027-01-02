# I09 · Client engagements

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I09-1 · Process a normal case

**Participants.** The consultant supplies evidence. The engagement partner decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Engagement terms](01-Engagement-terms.md) | Confirm retainer and rollover policy | client, period, included hours, rate | Exclude expired allowances |
| [Time approval](02-Time-approval.md) | Separate internal time from chargeable hours | consultant, task, approved hours, date | Reject overlapping approved entries |
| [Fee statement](03-Fee-statement.md) | Issue itemized incremental fees | retainer used, extras, disbursements | Do not rebill prior approved time |

**Release decision** — Are billable hours approved and unused? Run [ALG-I09-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I09-2 · Resolve an exception

A late time correction after invoicing must create a delta for review.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Engagement terms** with **Time approval** and the existing **Fee statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I09-3 · Correct a completed case

Start from the confirmed **Fee statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **chargeable utilization, unbilled fees** at the same cutoff. Do not resubmit the entire original case.

## UC-I09-4 · Retainer rollover

**Trigger and handling.** An engagement has three unused hours at month end. Confirm expiration, carry limit and the consumption order for prior-period hours.

**Required outcome.** Under a two-hour cap, move two hours and expire one. Never deduct the same hours again from current-period entitlement.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
