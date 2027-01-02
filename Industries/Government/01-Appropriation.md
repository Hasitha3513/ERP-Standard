# I23.01 · Appropriation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify the permitted funding line. This is step 1 of the government process **Public expenditure**.

## Evidence and screen

Present fund, programme, fiscal period, authorized limit together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized government source document and its effective policy.
2. Identify the permitted funding line. Open a new appropriation record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not borrow another programme balance implicitly.
4. Pass the accepted revision and unresolved quantities to [Commitment control](02-Commitment-control.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Department requester | Capture, correct a draft and submit appropriation evidence | Assigned scope only. Cannot approve own exception |
| Appropriation controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M11.01 · Budget scenarios](../../Budgeting/Budget-scenarios.md) | `budget`, `budget_line`, `budget_approval` |
| [M31.02 · Policies and obligations](../../Compliance/Policies-and-obligations.md) | `obligation`, `obligation_task` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not borrow another programme balance implicitly**. Show the unresolved item to the appropriation controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
