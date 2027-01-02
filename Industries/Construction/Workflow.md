# I06 · Contract certification

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I06-1 · Process a normal case

**Participants.** The quantity surveyor supplies evidence. The contract manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Site baseline](01-Site-baseline.md) | Freeze accepted work quantities | BOQ, quantity, agreed rate, site | Do not include pending variations |
| [Progress measurement](02-Progress-measurement.md) | Compare measured work with authorized ceiling | period, cumulative work, signed change | Flag decreases for correction review |
| [Retention release](03-Retention-release.md) | Issue incremental certificate and track holdback | certificate, retention, release evidence | Keep unpaid retention separate from due cash |

**Release decision** — Is cumulative work within the revised ceiling? Run [ALG-I06-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I06-2 · Resolve an exception

Revised measurement below an earlier certificate requires a linked correction.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Site baseline** with **Progress measurement** and the existing **Retention release** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I06-3 · Correct a completed case

Start from the confirmed **Retention release** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **uncertified work, retention ageing** at the same cutoff. Do not resubmit the entire original case.

## UC-I06-4 · Subcontractor contra charge

**Trigger and handling.** Site management supplies material to a subcontractor. Verify the signed issue and agreement before proposing a deduction on the next certificate.

**Required outcome.** Show gross certified work, recovery and retention as separate figures. A disputed deduction cannot silently change the BOQ rate.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
