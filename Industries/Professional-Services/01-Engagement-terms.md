# I09.01 · Engagement terms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm retainer and rollover policy. This is step 1 of the professional services process **Client engagements**.

## Evidence and screen

Present client, period, included hours, rate together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized professional services source document and its effective policy.
2. Confirm retainer and rollover policy. Open a new engagement terms record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude expired allowances.
4. Pass the accepted revision and unresolved quantities to [Time approval](02-Time-approval.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Consultant | Capture, correct a draft and submit engagement terms evidence | Assigned scope only. Cannot approve own exception |
| Engagement partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M17.04 · Opportunities and pipeline](../../CRM/Opportunities-and-pipeline.md) | `opportunity`, `deal_stage` |
| [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) | `customer_contract`, `contract_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude expired allowances**. Show the unresolved item to the engagement partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
