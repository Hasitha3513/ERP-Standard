# I23.03 · Expenditure return

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile programme expenditure. This is step 3 of the government process **Public expenditure**.

## Evidence and screen

Include actual, outstanding commitment, release, purpose on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Commitment control](02-Commitment-control.md) record and identify the lines still eligible for this step.
2. Reconcile programme expenditure. Compare with **Commitment control** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude released commitments from open totals.
4. Compare the approved outcome with **budget utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Department requester | Capture, correct a draft and submit expenditure return evidence | Assigned scope only. Cannot approve own exception |
| Appropriation controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M08.08 · Period close and statements](../../Accounts/Period-close-and-statements.md) | `fiscal_period`, `close_check` |
| [M31.04 · Audit and findings](../../Compliance/Audit-and-findings.md) | `audit`, `audit_finding` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude released commitments from open totals**. Show the unresolved item to the appropriation controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
