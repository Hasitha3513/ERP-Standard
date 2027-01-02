# I24.01 · Grant terms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Map eligible project activities to grant windows. This is step 1 of the ngos and nonprofits process **Restricted grant delivery**.

## Evidence and screen

Present donor, restricted purpose, dates, ceiling together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized ngos and nonprofits source document and its effective policy.
2. Map eligible project activities to grant windows. Open a new grant terms record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude unsupported dates.
4. Pass the accepted revision and unresolved quantities to [Cost attribution](02-Cost-attribution.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Programme officer | Capture, correct a draft and submit grant terms evidence | Assigned scope only. Cannot approve own exception |
| Grant controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.01 · Estimates and BOQ](../../Projects/Estimates-and-BOQ.md) | `project`, `boq_item` |
| [M11.01 · Budget scenarios](../../Budgeting/Budget-scenarios.md) | `budget`, `budget_line`, `budget_approval` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude unsupported dates**. Show the unresolved item to the grant controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
