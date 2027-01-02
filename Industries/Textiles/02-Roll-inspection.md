# I32.02 · Roll inspection

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record defect intervals. This is step 2 of the textiles process **Fabric roll accounting**.

## Evidence and screen

Show roll, measured length, width, defects side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Yarn allocation](01-Yarn-allocation.md) record and identify the lines still eligible for this step.
2. Record defect intervals. Compare the input to **Yarn allocation**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not count overlapping defects twice.
4. Pass the accepted revision and unresolved quantities to [Grade release](03-Grade-release.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Production clerk | Capture, correct a draft and submit roll inspection evidence | Assigned scope only. Cannot approve own exception |
| Mill supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.01 · Specifications and sampling](../../Quality/Specifications-and-sampling.md) | `specification`, `quality_limit` |
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not count overlapping defects twice**. Show the unresolved item to the mill supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
