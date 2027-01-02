# I57.01 · Placement contract

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Freeze agreed placement terms. This is step 1 of the media and advertising process **Advertising inventory**.

## Evidence and screen

Present campaign, channel, booked units, period together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized media and advertising source document and its effective policy.
2. Freeze agreed placement terms. Open a new placement contract record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Prevent overlapping exclusive slots.
4. Pass the accepted revision and unresolved quantities to [Delivery evidence](02-Delivery-evidence.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Campaign coordinator | Capture, correct a draft and submit placement contract evidence | Assigned scope only. Cannot approve own exception |
| Commercial manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M17.01 · Campaigns and consent](../../CRM/Campaigns-and-consent.md) | `campaign`, `campaign_member` |
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent overlapping exclusive slots**. Show the unresolved item to the commercial manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
