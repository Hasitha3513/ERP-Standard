# I17.03 · Results and progression

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Approve transcript and progression evidence. This is step 3 of the university process **Academic credits**.

## Evidence and screen

Include attempt, grade points, credits, status on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Term enrolment](02-Term-enrolment.md) record and identify the lines still eligible for this step.
2. Approve transcript and progression evidence. Compare with **Term enrolment** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude unresolved results under reviewed policy.
4. Compare the approved outcome with **credit completion** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Faculty administrator | Capture, correct a draft and submit results and progression evidence | Assigned scope only. Cannot approve own exception |
| Academic registrar | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) | `metric`, `metric_source` |
| [M32.04 · Schedules and exports](../../Reporting/Schedules-and-exports.md) | `report_schedule`, `report_delivery` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude unresolved results under reviewed policy**. Show the unresolved item to the academic registrar, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
