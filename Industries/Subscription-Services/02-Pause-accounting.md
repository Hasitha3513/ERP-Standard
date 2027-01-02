# I51.02 · Pause accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Combine overlapping eligible pauses. This is step 2 of the subscription services process **Recurring service plans**.

## Evidence and screen

Show service window, suspension, restart, reason side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Service periods](01-Service-periods.md) record and identify the lines still eligible for this step.
2. Combine overlapping eligible pauses. Compare the input to **Service periods**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not subtract the same date twice.
4. Pass the accepted revision and unresolved quantities to [Charge run](03-Charge-run.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Contract officer | Capture, correct a draft and submit pause accounting evidence | Assigned scope only. Cannot approve own exception |
| Billing manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.04 · Renewal pause and cancellation](../../Contract-Billing/Renewal-pause-and-cancellation.md) | `contract_amendment`, `amendment_impact` |
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not subtract the same date twice**. Show the unresolved item to the billing manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
