# I19 · Banking

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Branch settlement administration

**Decision to resolve** — Do core and settlement totals agree by batch?

Branch reconciler → Independent controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I19.01 · Batch intake](01-Batch-intake.md) | Import authorized core-system summaries | [M33.04 · Bank and clock adapters](../../Integrations/Bank-and-clock-adapters.md) · [M31.06 · Audit trail and evidence](../../Compliance/Audit-trail-and-evidence.md) |
| [I19.02 · Clearing comparison](02-Clearing-comparison.md) | Match distinct clearing references | [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) · [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) |
| [I19.03 · Suspense resolution](03-Suspense-resolution.md) | Route unmatched items to independent review | [M04.02 · Approval inbox](../../Workflow/Approval-inbox.md) · [M08.08 · Period close and statements](../../Accounts/Period-close-and-statements.md) |

**Additional workflow** — [Unmatched reversal](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Batch intake**, **Clearing comparison** and **Suspense resolution**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Suspense ageing, unmatched batches. Start with [Batch match rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A duplicate settlement reference must not be counted twice or clear another branch. Core banking decisions remain external.
- **Related cross-module example** — [V2 journey 90](../../V2/90-Record-to-report.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
