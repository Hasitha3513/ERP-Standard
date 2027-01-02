# I23 · Public expenditure

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I23-1 · Process a normal case

**Participants.** The department requester supplies evidence. The appropriation controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Appropriation](01-Appropriation.md) | Identify the permitted funding line | fund, programme, fiscal period, authorized limit | Do not borrow another programme balance implicitly |
| [Commitment control](02-Commitment-control.md) | Encumber approved orders | request, supplier award, reserved amount, expiry | Preserve tender evidence and conflict review |
| [Expenditure return](03-Expenditure-return.md) | Reconcile programme expenditure | actual, outstanding commitment, release, purpose | Exclude released commitments from open totals |

**Release decision** — Is funding authorized for this purpose and period? Run [ALG-I23-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I23-2 · Resolve an exception

A request exceeding authority remains pending a formally recorded budget decision.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Appropriation** with **Commitment control** and the existing **Expenditure return** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I23-3 · Correct a completed case

Start from the confirmed **Expenditure return** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **programme headroom, open commitments** at the same cutoff. Do not resubmit the entire original case.

## UC-I23-4 · Year-end open commitment

**Trigger and handling.** A purchase was authorized in one period but delivered in the next. Record open obligations and obtain the approved lapse or carry-forward decision.

**Required outcome.** Do not release an old commitment and also charge the full amount to both years. Reconcile each period with its documented authority.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
