# I08 · Agriculture

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Field harvest

**Decision to resolve** — Is the full net weight classified?

Field clerk → Estate manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I08.01 · Crop cycle](01-Crop-cycle.md) | Assign field work to a growing cycle | [M28.02 · Work breakdown and resources](../../Projects/Work-breakdown-and-resources.md) · [M15.01 · Shifts and rosters](../../Attendance/Shifts-and-rosters.md) |
| [I08.02 · Weigh ticket](02-Weigh-ticket.md) | Calculate collected net weight | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I08.03 · Grading](03-Grading.md) | Reconcile saleable weight with intake | [M27.02 · Inspections](../../Quality/Inspections.md) · [M16.03 · Variable pay and arrears](../../Payroll/Variable-pay-and-arrears.md) |

**Additional workflow** — [Shared harvest ticket](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Crop cycle**, **Weigh ticket** and **Grading**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Yield per hectare, grading loss. Start with [Yield per hectare](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A repeated scale ticket must not create another harvest lot or wage input.
- **Related cross-module example** — [V2 journey 70](../../V2/70-Plan-to-produce.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[HR](../../HR/README.md) · [Attendance](../../Attendance/README.md) · [Inventory](../../Inventory/README.md) · [Manufacturing](../../Manufacturing/README.md) · [Quality](../../Quality/README.md)

### Additional requirements

Estate blocks, crop cycles, field tasks, weigh tickets, piece rates, input issues and grading.

### Pilot workflow

Assign field work → capture harvest → weigh → grade → store → sell.

### Acceptance test

One weigh ticket feeds stock and approved earnings once. Compare graded weight plus waste to harvest.
