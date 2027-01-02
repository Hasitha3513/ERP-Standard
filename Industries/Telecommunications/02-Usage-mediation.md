# I25.02 · Usage mediation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Normalize usage into the rated unit. This is step 2 of the telecommunications process **Subscriber usage**.

## Evidence and screen

Show source event, timestamp, units, service type side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Plan activation](01-Plan-activation.md) record and identify the lines still eligible for this step.
2. Normalize usage into the rated unit. Compare the input to **Plan activation**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Reject duplicates and isolate late events.
4. Pass the accepted revision and unresolved quantities to [Allowance rating](03-Allowance-rating.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Service administrator | Capture, correct a draft and submit usage mediation evidence | Assigned scope only. Cannot approve own exception |
| Billing controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M33.05 · Retries and reconciliation](../../Integrations/Retries-and-reconciliation.md) | `integration_job`, `job_attempt`, `message_receipt` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject duplicates and isolate late events**. Show the unresolved item to the billing controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
