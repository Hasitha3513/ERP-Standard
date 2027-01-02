# I24 · Restricted grant delivery

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I24-1 · Process a normal case

**Participants.** The programme officer supplies evidence. The grant controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Grant terms](01-Grant-terms.md) | Map eligible project activities to grant windows | donor, restricted purpose, dates, ceiling | Exclude unsupported dates |
| [Cost attribution](02-Cost-attribution.md) | Split shared expenses between approved grants | invoice, project, donor share, evidence | Prevent reporting one cost twice |
| [Donor report](03-Donor-report.md) | Reconcile receipts and eligible costs | period, eligible spend, disbursement, balance | Separate committed costs from paid costs |

**Release decision** — Do assigned shares stay within eligible expenditure? Run [ALG-I24-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I24-2 · Resolve an exception

An unsupported expense stays outside the donor claim until resolved and retains its original accounting entry.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Grant terms** with **Cost attribution** and the existing **Donor report** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I24-3 · Correct a completed case

Start from the confirmed **Donor report** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **grant utilization, unsupported expenditure** at the same cutoff. Do not resubmit the entire original case.

## UC-I24-4 · Donor budget reclassification

**Trigger and handling.** A cost transfer between restricted categories requires evidence that both the original and new category are eligible and the donor decision permits it.

**Required outcome.** Reverse the original attribution and apply the revised amount once. Retain the previously submitted report and identify any amendment required.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
