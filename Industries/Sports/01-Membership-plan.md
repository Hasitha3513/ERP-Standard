# I48.01 · Membership plan

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify active access on booking date. This is step 1 of the sports and member clubs process **Membership and facilities**.

## Evidence and screen

Present member, active dates, entitlement, freeze together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized sports and member clubs source document and its effective policy.
2. Verify active access on booking date. Open a new membership plan record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Respect membership suspensions.
4. Pass the accepted revision and unresolved quantities to [Court scheduling](02-Court-scheduling.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Club coordinator | Capture, correct a draft and submit membership plan evidence | Assigned scope only. Cannot approve own exception |
| Club manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) | `customer_contract`, `contract_charge` |
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **respect membership suspensions**. Show the unresolved item to the club manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
