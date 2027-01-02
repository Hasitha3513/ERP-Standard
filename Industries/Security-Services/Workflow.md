# I36 · Guard service contracts

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I36-1 · Process a normal case

**Participants.** The roster planner supplies evidence. The operations manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Post requirements](01-Post-requirements.md) | Define contract coverage by interval | client site, shift, required count, qualification | Exclude expired qualifications |
| [Duty attendance](02-Duty-attendance.md) | Compare verified attendance with requirements | assignment, actual start, actual end, substitute | Reject simultaneous assignment at separate sites |
| [Service statement](03-Service-statement.md) | Present verified service to client | covered minutes, gaps, agreed rate, exception | Keep staff payroll distinct from client billing |

**Release decision** — Did staffing meet the requirement throughout? Run [ALG-I36-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I36-2 · Resolve an exception

Escalate uncovered intervals to the contract owner and preserve approved substitutes.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Post requirements** with **Duty attendance** and the existing **Service statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I36-3 · Correct a completed case

Start from the confirmed **Service statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **coverage gaps, disputed hours** at the same cutoff. Do not resubmit the entire original case.

## UC-I36-4 · Last-minute substitution

**Trigger and handling.** A replacement guard covers only part of a missed assignment. Verify current assignment eligibility and intersect actual minutes with the original gap.

**Required outcome.** Count overlapping minutes once. Preserve uncovered minutes and reconcile actual employee time separately from client service credit.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
