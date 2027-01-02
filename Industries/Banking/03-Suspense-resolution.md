# I19.03 · Suspense resolution

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Route unmatched items to independent review. This is step 3 of the banking process **Branch settlement administration**.

## Evidence and screen

Include difference, owner, evidence, disposition on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Clearing comparison](02-Clearing-comparison.md) record and identify the lines still eligible for this step.
2. Route unmatched items to independent review. Compare with **Clearing comparison** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not create balancing entries automatically.
4. Compare the approved outcome with **batch match rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Branch reconciler | Capture, correct a draft and submit suspense resolution evidence | Assigned scope only. Cannot approve own exception |
| Independent controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M04.02 · Approval inbox](../../Workflow/Approval-inbox.md) | `approval_case`, `approval_task`, `approval_history` |
| [M08.08 · Period close and statements](../../Accounts/Period-close-and-statements.md) | `fiscal_period`, `close_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not create balancing entries automatically**. Show the unresolved item to the independent controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
