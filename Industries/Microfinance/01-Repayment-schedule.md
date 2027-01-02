# I21.01 · Repayment schedule

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Load a reviewed payment schedule. This is step 1 of the microfinance process **Field collections**.

## Evidence and screen

Present agreement, instalment, due date, approved amount together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized microfinance source document and its effective policy.
2. Load a reviewed payment schedule. Open a new repayment schedule record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** No automated credit eligibility decisions.
4. Pass the accepted revision and unresolved quantities to [Field receipt](02-Field-receipt.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Collection officer | Capture, correct a draft and submit repayment schedule evidence | Assigned scope only. Cannot approve own exception |
| Branch supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |
| [M08.03 · Receivables](../../Accounts/Receivables.md) | `receivable`, `ar_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **no automated credit eligibility decisions**. Show the unresolved item to the branch supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
