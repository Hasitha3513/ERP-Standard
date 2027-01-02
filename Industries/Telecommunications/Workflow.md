# I25 · Subscriber usage

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I25-1 · Process a normal case

**Participants.** The service administrator supplies evidence. The billing controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Plan activation](01-Plan-activation.md) | Confirm the effective service window | subscriber token, plan revision, entitlement, activation time | Keep network provisioning separate from billing |
| [Usage mediation](02-Usage-mediation.md) | Normalize usage into the rated unit | source event, timestamp, units, service type | Reject duplicates and isolate late events |
| [Allowance rating](03-Allowance-rating.md) | Apply the selected plan to the period | bucket, included units, overage, rate | Preserve old tariff versions for corrections |

**Release decision** — Is every included event unique and eligible? Run [ALG-I25-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I25-2 · Resolve an exception

An event received after invoice close enters a linked adjustment run.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Plan activation** with **Usage mediation** and the existing **Allowance rating** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I25-3 · Correct a completed case

Start from the confirmed **Allowance rating** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unrated usage, disputed charges** at the same cutoff. Do not resubmit the entire original case.

## UC-I25-4 · Plan change during a session

**Trigger and handling.** A subscriber switches plans midway through a measured period. Determine whether verified usage can be split by event time under the contract.

**Required outcome.** If only an aggregate reading exists, seek an approved allocation method. Do not invent a timestamp or grant two full allowances.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
