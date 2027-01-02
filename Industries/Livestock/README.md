# I46 · Livestock

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Herd register

**Decision to resolve** — Does verified headcount balance?

Farm recorder → Herd manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I46.01 · Animal register](01-Animal-register.md) | Verify individual identification | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M12.03 · Custody and verification](../../Assets/Custody-and-verification.md) |
| [I46.02 · Group movement](02-Group-movement.md) | Transfer custody with paired evidence | [M22.04 · Transfers and transit](../../Inventory/Transfers-and-transit.md) · [M31.06 · Audit trail and evidence](../../Compliance/Audit-trail-and-evidence.md) |
| [I46.03 · Herd census](03-Herd-census.md) | Reconcile individual and group totals | [M22.06 · Physical counts](../../Inventory/Physical-counts.md) · [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) |

**Additional workflow** — [Group transfer across cutoff](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Animal register**, **Group movement** and **Herd census**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Headcount difference, unresolved transfers. Start with [Census coverage](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A missing tag prompts a recount and owner review instead of automatic disposal.
- **Related cross-module example** — [V2 journey 10](../../V2/10-Acquire-to-dispose.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
