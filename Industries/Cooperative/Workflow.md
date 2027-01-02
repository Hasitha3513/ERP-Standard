# I41 · Member patronage

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I41-1 · Process a normal case

**Participants.** The member registrar supplies evidence. The committee reviewer decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Member register](01-Member-register.md) | Verify period eligibility | member, membership dates, class, status | Exclude ineligible periods from participation |
| [Trading record](02-Trading-record.md) | Summarize qualifying net activity | member, transaction, eligible value, return | Keep member shares separate from trade |
| [Approved allocation](03-Approved-allocation.md) | Allocate only the authorized distribution pool | pool, eligible weight, share, balance | Do not distribute when total eligible activity is zero |

**Release decision** — Do allocations equal the approved pool? Run [ALG-I41-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I41-2 · Resolve an exception

A disputed transaction triggers a revised review before any release of affected amounts.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Member register** with **Trading record** and the existing **Approved allocation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I41-3 · Correct a completed case

Start from the confirmed **Approved allocation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **active members, allocation residual** at the same cutoff. Do not resubmit the entire original case.

## UC-I41-4 · Member resignation

**Trigger and handling.** A member exits during the allocation period. Apply committee-approved eligibility dates to trade activity and review outstanding credits separately.

**Required outcome.** Retain historical participation and explain excluded activity. Membership closure alone cannot authorize a payout.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
