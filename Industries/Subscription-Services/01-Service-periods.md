# I51.01 · Service periods

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Freeze effective plan terms. This is step 1 of the subscription services process **Recurring service plans**.

## Evidence and screen

Present agreement, rate, start, end together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized subscription services source document and its effective policy.
2. Freeze effective plan terms. Open a new service periods record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep tenant fees separate from provider charges.
4. Pass the accepted revision and unresolved quantities to [Pause accounting](02-Pause-accounting.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Contract officer | Capture, correct a draft and submit service periods evidence | Assigned scope only. Cannot approve own exception |
| Billing manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) | `customer_contract`, `contract_charge` |
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep tenant fees separate from provider charges**. Show the unresolved item to the billing manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
