# I17 · Academic credits

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I17-1 · Process a normal case

**Participants.** The faculty administrator supplies evidence. The academic registrar decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Programme structure](01-Programme-structure.md) | Publish the approved curriculum revision | programme, course, prerequisite, credits | Do not apply a later curriculum retrospectively |
| [Term enrolment](02-Term-enrolment.md) | Check prerequisites and overlapping sessions | student, course, capacity, conflict | Protect reserved and waitlisted seats |
| [Results and progression](03-Results-and-progression.md) | Approve transcript and progression evidence | attempt, grade points, credits, status | Exclude unresolved results under reviewed policy |

**Release decision** — Are counted attempts eligible and complete? Run [ALG-I17-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I17-2 · Resolve an exception

An appeal creates a revised approved transcript and retains the original release.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Programme structure** with **Term enrolment** and the existing **Results and progression** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I17-3 · Correct a completed case

Start from the confirmed **Results and progression** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **credit completion, waitlist size** at the same cutoff. Do not resubmit the entire original case.

## UC-I17-4 · Repeat course attempt

**Trigger and handling.** A learner repeats a three-credit course. Obtain the programme policy that specifies replacement, best attempt or both attempts for GPA.

**Required outcome.** Retain both attempts on the academic history. Distinguish credits earned toward graduation from credits included in a GPA denominator.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
