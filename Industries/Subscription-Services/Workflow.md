# I51 · Recurring service plans

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I51-1 · Process a normal case

**Participants.** The contract officer supplies evidence. The billing manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Service periods](01-Service-periods.md) | Freeze effective plan terms | agreement, rate, start, end | Keep tenant fees separate from provider charges |
| [Pause accounting](02-Pause-accounting.md) | Combine overlapping eligible pauses | service window, suspension, restart, reason | Do not subtract the same date twice |
| [Charge run](03-Charge-run.md) | Apply agreed proration and usage | interval, eligible days, excess units, invoice | Do not charge an interval twice |

**Release decision** — Is each billable interval unique and supported? Run [ALG-I51-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I51-2 · Resolve an exception

Backdated cancellation after issue needs a linked credit rather than editing the issued bill.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Service periods** with **Pause accounting** and the existing **Charge run** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I51-3 · Correct a completed case

Start from the confirmed **Charge run** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **net recurring charges, paused accounts** at the same cutoff. Do not resubmit the entire original case.

## UC-I51-4 · Backdated service credit

**Trigger and handling.** A service pause is authorized after the invoice has been issued. Intersect it with the prior charged dates and subtract any credited days.

**Required outcome.** Issue a linked adjustment for the newly eligible days only. Keep the old invoice rendering and original service history.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
