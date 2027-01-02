# I11 · Hospital administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I11-1 · Process a normal case

**Participants.** The admissions officer supplies evidence. The claims reviewer decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Encounter registration](01-Encounter-registration.md) | Link outpatient or inpatient administrative episode | encounter, payer reference, visit type, booking | Keep clinical details in the authorized clinical system |
| [Charge authorization](02-Charge-authorization.md) | Check approved administrative charge | service reference, approved ceiling, charge, evidence | Do not infer clinical necessity or approval |
| [Claim remittance](03-Claim-remittance.md) | Apply confirmed payer and patient allocations | claim, payer response, patient share, adjustment | Disputed charges stay in review |

**Release decision** — Does the allocation match the authorized charge? Run [ALG-I11-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I11-2 · Resolve an exception

A rejected claim must not generate a duplicate patient invoice or publish restricted encounter details.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Encounter registration** with **Charge authorization** and the existing **Claim remittance** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I11-3 · Correct a completed case

Start from the confirmed **Claim remittance** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unmatched remittances, disputed claims** at the same cutoff. Do not resubmit the entire original case.

## UC-I11-4 · Overlapping payer replies

**Trigger and handling.** Two payer messages reference the same administrative service. Match each to the authorized responsibility order before any patient statement is issued.

**Required outcome.** A corrected payer reply supersedes its earlier version. A separate secondary payer may apply only to the unresolved portion under approved evidence.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
