# I49.02 · Gateway event

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify and deduplicate payment events. This is step 2 of the e commerce process **Online order settlement**.

## Evidence and screen

Show provider, event ID, order, amount side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Basket hold](01-Basket-hold.md) record and identify the lines still eligible for this step.
2. Verify and deduplicate payment events. Compare the input to **Basket hold**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Never treat authorization alone as capture.
4. Pass the accepted revision and unresolved quantities to [Payout match](03-Payout-match.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Channel operator | Capture, correct a draft and submit gateway event evidence | Assigned scope only. Cannot approve own exception |
| Settlement reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M20.03 · Gateway payments and refunds](../../E-Commerce/Gateway-payments-and-refunds.md) | `gateway_payment`, `gateway_event` |
| [M33.02 · Webhooks and events](../../Integrations/Webhooks-and-events.md) | `webhook`, `hook_attempt` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **never treat authorization alone as capture**. Show the unresolved item to the settlement reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
