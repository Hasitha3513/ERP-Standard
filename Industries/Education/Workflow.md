# I10 · School administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I10-1 · Process a normal case

**Participants.** The school registrar supplies evidence. The principal decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Admissions](01-Admissions.md) | Confirm place and authorized guardian | student reference, guardian, cohort, year | Do not expose sibling records through shared contacts |
| [Class and assessment](02-Class-and-assessment.md) | Record attendance and moderated marks | class, term, attendance, assessment | Missing marks must stay distinct from zero |
| [Fee allocation](03-Fee-allocation.md) | Allocate household receipts to named learners | learner, charge, concession, payer | Keep learner balances separate |

**Release decision** — Is the payer authorized for every selected balance? Run [ALG-I10-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I10-2 · Resolve an exception

An unverified guardian cannot download attendance or financial statements.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Admissions** with **Class and assessment** and the existing **Fee allocation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I10-3 · Correct a completed case

Start from the confirmed **Fee allocation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **attendance completeness, unpaid fees** at the same cutoff. Do not resubmit the entire original case.

## UC-I10-4 · Mid-term withdrawal

**Trigger and handling.** Record last active attendance, cancel future sessions and identify any approved fee concession or refundable deposit separately.

**Required outcome.** Keep the original issued bill visible. Process authorized credits against eligible terms only and remove future guardian access as required.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
