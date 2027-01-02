# I20 · Claims administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I20-1 · Process a normal case

**Participants.** The claims handler supplies evidence. The claims supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Policy snapshot](01-Policy-snapshot.md) | Capture coverage evidence for review | policy reference, incident date, version, claimant token | Never infer eligibility from current status alone |
| [Claim assessment](02-Claim-assessment.md) | Record the authorized assessor outcome | claim, evidence, authorized amount, prior decision | Flag overlapping or duplicate incidents |
| [Settlement control](03-Settlement-control.md) | Match approved settlement to disbursement | beneficiary token, release, paid, pending | Exclude unconfirmed payments from new release capacity |

**Release decision** — Is the proposed payout within approved authority? Run [ALG-I20-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I20-2 · Resolve an exception

A revised beneficiary invalidates release approval and needs verification before resubmission.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Policy snapshot** with **Claim assessment** and the existing **Settlement control** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I20-3 · Correct a completed case

Start from the confirmed **Settlement control** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unpaid approved claims, duplicate flags** at the same cutoff. Do not resubmit the entire original case.

## UC-I20-4 · Supplementary claim

**Trigger and handling.** A second assessment is submitted after a partial payout. Distinguish a replacement authorized total from an additional approved amount.

**Required outcome.** When the revised total is 90000 and 75000 was paid, only 15000 remains before pending reservations. A replacement is never added as a fresh 90000.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
